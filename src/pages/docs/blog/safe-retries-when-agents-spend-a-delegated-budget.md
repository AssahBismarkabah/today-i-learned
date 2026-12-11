---
layout: ../../../layouts/BlogPostLayout.astro
title: Safe Retries When Agents Spend a Delegated Budget
date: 2026-12-11
description: When an agent loses a reply and retries, checking its budget first can hide a result it already paid for. Here's how dac-plane avoids that, and a change I'd suggest for the AAuth Budgets draft.
category: technical
tags: ["agents", "idempotency", "budgets", "dac-plane", "openid"]
---

When you delegate work to an agent, you usually hand it a budget along with it. The agent can spend up to that amount on your behalf, calling model APIs or tools that charge per request, and the services it calls make sure it never goes over. That works well until a reply goes missing: the agent sent a request, the network dropped the answer, and now it doesn't know whether the request went through, so the obvious thing for it to do is send the request again. The question I want to answer in this post is how we make sure an agent spending a delegated budget can find out what happened to a request without paying for it twice, and without being refused for money it has already spent.

This month a [thread on the OpenID AAuth working group list](https://lists.openid.net/pipermail/openid-specs-aauth/2026-December/000034.html) raised the same question about the AAuth Budgets draft, which is the standard being written for how agents carry and spend delegated budgets. dac-plane has to deal with the same situation, so I went back to its code to see how we handle it and ran the tests that cover it, which led me to a change I'd suggest for the draft. What I found is that finding out what happened to a request and asking for it to be done again are two different things, and a system that spends money on someone's behalf should treat them differently.

## a lost reply and a refused retry

King Yew Choo started the thread with a question about section 12.3 of the draft, and the example in that post is the one I'll use here. An agent has a token worth 10 units and sends a request capped at 8. The resource runs it, charges 4, and the reply gets lost on the way back. The agent retries, and by now the resource only has 6 units left on that token. If the resource checks the budget first, it sees 8 against 6 and refuses, so the agent has paid 4 for a result it will never see.

![An agent's request is charged 4 units but the reply is lost. Its retry is refused when checked against the budget, and gets the original result when checked against the stored record.](/images/blog/safe-retries-when-agents-spend-a-delegated-budget/lost-reply.svg)

The refusal isn't always wrong, though. If the first request never arrived and something else spent those 4 units, there is nothing to recover and refusing is correct. The agent can't tell these two cases apart from its side, but the resource can, because it either has a record of the first request or it doesn't. So the fix has to come from the resource looking at its records before it looks at the budget.

## what AAuth Budgets says about lost replies

In the [AAuth Budgets draft](https://openid.net/specs/aauth-budgets-1_0-00.html), the resource reserves the most a request could cost, runs it, charges what it actually cost, and reports what's left in an `AAuth-Budget` header on the response. The agent learns what it spent from that response, so when the response is lost, it loses the number too.

Section 12.3 tells the agent to be careful. It has to assume the lost request cost as much as the resource reserved for it, or its maximum if it never saw a reservation, and it shouldn't retry until a newer response tells it the real balance. That protects the budget, but it puts all the work on the agent, even though the resource is the one that knows what happened.

There's one place where the draft already does better, which is deferred delivery (section 13.3). There the resource holds a request and gives the agent a URL to poll, and if the agent loses the reply to the poll that completed it, polling again returns the stored result without charging a second time. So the draft already accepts that handing back a stored result isn't new work, but only for requests the resource chose to hold.

The thread proposes extending that to ordinary calls. If a retry matches the original exactly, with the same resource, operation, payload, Idempotency-Key and token, the resource would answer from its record instead of checking the budget again. [Dan I replied](https://lists.openid.net/pipermail/openid-specs-aauth/2026-December/000042.html) in support, with two conditions I agree with: the retry has to be identical, and the resource has to publish how long it keeps those records and refuse a retry once a record is gone, instead of running the request again.

## checking the key before the budget in dac-plane

[dac-plane](https://github.com/dac-plane/dac-plane) is the open source control plane for agent tasks that I work on. Its budgets are its own rather than AAuth tokens, but submitting a task to it runs into the same problem, because a client asks for work, dac-plane reserves budget for it, and the reply can get lost.

We handle that with a key the client picks for every command (the code calls it a nonce). dac-plane stores the key, a hash of the payload and the result in the same database transaction that does the work and reserves the budget, and it writes the key before any of that work runs:

```go
switch inserted, err := store.InsertCommandRecord(ctx, uow, store.CommandRecord{
	Tenant: principal.Tenant, Principal: principal.ID, Command: kind, Nonce: cmd.Nonce,
	RequestDigest: digest, CreatedAt: at,
}); {
case err != nil:
	return nil, err
case !inserted:
	// The nonce is already bound: committed earlier, or by a concurrent
	// duplicate this insert waited for. Replay it.
	record, err := store.GetCommandRecord(ctx, uow, principal.Tenant, principal.ID, kind, cmd.Nonce)
	if err != nil {
		return nil, err
	}
	if record.RequestDigest != digest {
		return nil, ErrPayloadMismatch
	}
	...
	return record.Result, nil
```

([application.go](https://github.com/dac-plane/dac-plane/blob/efc4e25a55710e9e6919b389f3b5d952919436bc/internal/application/application.go#L131-L175))

If the key is already there, dac-plane hands back the stored result and never reaches the budget, so in the 8-against-6 case the retry gets the original task back, which is what the thread is asking for. If someone reuses a key with a different payload, they get `ErrPayloadMismatch`, so a key can't be used to sneak new work past the budget.

Copies that arrive at the same time are handled a little differently from the thread's proposal. The thread suggests answering them with a 409 and keeping the original reservation. In dac-plane the second copy waits on the database row the first is writing, then reads its result once it commits. In [our tests](https://github.com/dac-plane/dac-plane/blob/efc4e25a55710e9e6919b389f3b5d952919436bc/internal/application/submit_integration_test.go#L350-L377), four copies sent at once with the same key end up as one task and one dispatch. Waiting is easier on the client, while a 409 frees the connection sooner, and both keep the guarantee that matters, which is one reservation and one charge.

We also keep these records forever. That's why dac-plane never has to answer Dan's question about whether a missing record means it expired or the request never arrived. If nothing is ever deleted, a missing record can only mean the request is new. A resource that does delete old records has to say when, and refuse anything older, because running it again might charge twice.

## looking up the outcome instead of resending

Both the thread's proposal and our submission path still make the agent send the whole request again so the other side can recognize it, and I think this can be better. When it's the budget that stopped the agent, it doesn't want the work done again, it only wants to know whether the first request went through.

dac-plane's tool calls already work that way. When the worker calls a connector and loses the reply, it marks the call as unknown, and later asks the connector for the result by operation id, using a separate method called `read_call` that can only read and never runs the call again ([connector.go](https://github.com/dac-plane/dac-plane/blob/efc4e25a55710e9e6919b389f3b5d952919436bc/internal/worker/connector.go#L130-L200)).

We have [a test](https://github.com/dac-plane/dac-plane/blob/efc4e25a55710e9e6919b389f3b5d952919436bc/internal/httpapi/connector_cancellation_integration_test.go) for this. It revokes the agent's access in the middle of a `create_comment` call, once before the comment is written and once after. When access is revoked before the comment is written, no comment is created. When it's revoked after the comment is written but before the reply comes back, exactly one comment exists, and the worker recovers its result through `read_call` without sending the write again, while any new comment request is denied. So even though the agent has lost the right to act, it can still find out what it already did.

My suggestion for section 12.3 is to make the same split. A resource could offer a lookup by Idempotency-Key that can't run the request and isn't charged. It would say whether a matching request completed, is still pending, or is unknown, and for a completed one it would return the stored result and what it cost. An agent with nothing left on its token could still use it, because it never sends a chargeable request again, and if the lookup says unknown, the agent falls back to what 12.3 already tells it to do.

<!-- TODO: link the list reply once it is out of moderation -->
