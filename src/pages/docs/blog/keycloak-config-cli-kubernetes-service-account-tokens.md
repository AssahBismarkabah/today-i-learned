---
layout: ../../../layouts/BlogPostLayout.astro
title: "keycloak-config-cli: logging in to Keycloak with Kubernetes service account tokens"
date: 2026-12-09
description: Configure keycloak-config-cli to authenticate to Keycloak with a short-lived Kubernetes service account token.
category: technical
tags: ["keycloak", "kubernetes", "security", "devops"]
---

Most teams that run keycloak-config-cli in Kubernetes give it the Keycloak admin password. Our own Helm chart does it by default: `KEYCLOAK_USER: admin` in `values.yaml`, and `KEYCLOAK_PASSWORD` read from a Kubernetes Secret. It works, and it's the setup you find in almost every example.

The problem is what that Secret is. It's the master realm admin password, so anyone who can read Secrets in that namespace has full control over Keycloak. It doesn't expire. If it leaks, it stays valid until somebody rotates it by hand, and rotating it means changing Keycloak, the Secret, and every other place the password was copied to. In practice that almost never happens.

Moving to a confidential client with a client secret makes the permissions smaller, but it doesn't change the shape of the problem. It's still a long-lived shared secret sitting in the cluster. And the job that uses it runs a few times a day for a minute or two. It needs admin rights for minutes, and holds a credential that's valid forever.

Since keycloak-config-cli 6.6.0 there's another option. The pod that runs the import already has an identity: a service account token that the cluster signs and rotates. Keycloak can be told to trust the cluster as an issuer, and the CLI can log in with that token. Nothing is stored.

Everything below was run on a kind cluster with Keycloak 26.8.1 and keycloak-config-cli 6.6.0, and checked against the [Keycloak documentation for Kubernetes identity providers](https://www.keycloak.org/docs/latest/server_admin/index.html#_identity_broker_kubernetes).

## What the pod already has

Every pod can get a token from the kubelet that says who it is. The token is a JWT signed by the Kubernetes API server. You can ask for one with your own audience and lifetime through a [projected volume](https://kubernetes.io/docs/tasks/configure-pod-container/configure-service-account/#serviceaccount-token-volume-projection):

```yaml
volumes:
  - name: client-assertion
    projected:
      sources:
        - serviceAccountToken:
            path: keycloak
            audience: http://keycloak.keycloak.svc:8080/realms/master
            expirationSeconds: 600
```

Decoded, the token looks like this:

![The projected token next to the default token, decoded](keycloak-config-cli-kubernetes-service-account-tokens/terminal-claims.png)

`iss` is the cluster, `sub` names the namespace and the service account, `aud` is what we asked for, and it lives for 600 seconds. The second token in the image is the one every pod gets by default. It's signed by the same cluster for the same service account, but its audience is the API server and in kind it lives for a year. We'll come back to why that one can't be used.

OAuth already has a standard way to log in with a token like this instead of a secret: client assertions ([RFC 7523](https://www.rfc-editor.org/rfc/rfc7523)). The client sends a signed JWT to the token endpoint, and the server checks the signature instead of comparing a secret.

## What goes over the wire

When the CLI asks Keycloak for an access token, the request looks like this:

```
POST /realms/master/protocol/openid-connect/token
grant_type=client_credentials
client_assertion_type=urn:ietf:params:oauth:client-assertion-type:jwt-bearer
client_assertion=<the projected token>
```

There's no `client_id`, no `client_secret`, and no Basic header. Keycloak works out which client is logging in from the token itself.

![How the token gets from the cluster to Keycloak and back](keycloak-config-cli-kubernetes-service-account-tokens/architecture.png)

## How Keycloak decides

Keycloak added this as ["Signed JWT - Federated"](https://www.keycloak.org/docs/latest/server_admin/index.html#_client-credentials) client authentication together with a [Kubernetes identity provider](https://www.keycloak.org/docs/latest/server_admin/index.html#_identity_broker_kubernetes). In 26.4 both were behind feature flags (`client-auth-federated` in preview, `kubernetes-service-accounts` experimental), 26.5 moved both to preview, and [since 26.6](https://www.keycloak.org/docs/latest/release_notes/index.html#keycloak-26-6-0) both are on by default.

A login goes through these checks:

1. It reads `iss` from the token and looks for an identity provider of the client assertion type with that issuer. Here that's the Kubernetes provider with issuer `https://kubernetes.default.svc.cluster.local`.
2. It looks for a client whose federated issuer is that provider's alias and whose federated subject matches `sub`. That's how it finds the client without a `client_id`.
3. It checks the signature. It reads the cluster's discovery document at `<issuer>/.well-known/openid-configuration`, follows `jwks_uri` to the signing keys, and caches them. When the issuer matches, it sends its own pod's service account token with those requests.
4. It checks the audience. It must be exactly the realm's issuer URL (here `http://keycloak.keycloak.svc:8080/realms/master`), and only one audience is allowed.
5. It checks the age. A token issued more than an hour ago is refused, unless you change the maximum on the identity provider.

One thing is different from ordinary "Signed JWT" client authentication. There, every assertion needs a unique `jti` and Keycloak refuses to see the same one twice. For Kubernetes tokens, [Keycloak allows reuse](https://www.keycloak.org/docs/latest/server_admin/index.html#_identity_broker_kubernetes). That's what makes it possible to read the same file again during a run, since the kubelet only replaces it every few minutes.

The cluster side needs nothing special. Kubernetes binds `system:service-account-issuer-discovery` to `system:serviceaccounts` [by default](https://kubernetes.io/docs/tasks/configure-pod-container/configure-service-account/#service-account-issuer-discovery), so any service account, including Keycloak's, can read the discovery document. And since 26.6, Keycloak trusts the cluster CA on its own when it runs in a pod ([`truststore-kubernetes-enabled`](https://www.keycloak.org/server/keycloak-truststore#_cluster_ca_certificates_kubernetes_and_openshift), on by default), so it can call the API server over HTTPS without extra truststore settings.

![The cluster's discovery document, the default RBAC binding, and Keycloak picking up the cluster CA](keycloak-config-cli-kubernetes-service-account-tokens/terminal-cluster.png)

## Setting it up

Something has to create the identity provider and the client first, and that something needs admin rights once. We used the temporary admin Keycloak creates at first start, and let keycloak-config-cli apply this to the master realm:

```yaml
realm: master
identityProviders:
  - alias: kubernetes
    providerId: kubernetes
    enabled: true
    config:
      issuer: https://kubernetes.default.svc.cluster.local
clients:
  - clientId: keycloak-config-cli
    enabled: true
    publicClient: false
    standardFlowEnabled: false
    serviceAccountsEnabled: true
    clientAuthenticatorType: federated-jwt
    attributes:
      jwt.credential.issuer: kubernetes
      jwt.credential.sub: system:serviceaccount:keycloak-config:keycloak-config-cli
users:
  - username: service-account-keycloak-config-cli
    serviceAccountClientId: keycloak-config-cli
    realmRoles:
      - admin
```

That's the last time a password is used. After it, the temporary admin can be deleted. In the admin console the provider and the client look like this:

![The Kubernetes identity provider in the admin console](keycloak-config-cli-kubernetes-service-account-tokens/console-idp-kubernetes.png)

![The client using Signed JWT - Federated](keycloak-config-cli-kubernetes-service-account-tokens/console-client-credentials.png)

We gave the client the `admin` role to replace the admin password one for one. If the CLI only manages one realm, the client can live in that realm instead, with `realm-management` roles.

The Job then only needs the client id and the path to the token file:

```yaml
spec:
  serviceAccountName: keycloak-config-cli
  containers:
    - name: keycloak-config-cli
      image: adorsys/keycloak-config-cli:6.6.0-26.8.1
      env:
        - {name: KEYCLOAK_URL, value: "http://keycloak.keycloak.svc:8080"}
        - {name: KEYCLOAK_LOGINREALM, value: master}
        - {name: KEYCLOAK_GRANTTYPE, value: client_credentials}
        - {name: KEYCLOAK_CLIENTID, value: keycloak-config-cli}
        - {name: KEYCLOAK_CLIENTASSERTIONFILE, value: /var/run/secrets/tokens/keycloak}
      volumeMounts:
        - {name: client-assertion, mountPath: /var/run/secrets/tokens, readOnly: true}
  volumes:
    - name: client-assertion
      projected:
        sources:
          - serviceAccountToken:
              path: keycloak
              audience: http://keycloak.keycloak.svc:8080/realms/master
              expirationSeconds: 600
```

It imported our test realm in 0.8 seconds:

![The Job's settings and its run](keycloak-config-cli-kubernetes-service-account-tokens/terminal-secretless.png)

On the Keycloak side, the login shows up as a normal `CLIENT_LOGIN` event with `client_auth_method=federated-jwt`, and the issuer and subject of the token it used:

![The login event in Keycloak](keycloak-config-cli-kubernetes-service-account-tokens/console-events.png)

## What the CLI does with the token

The CLI doesn't change how the Keycloak admin client logs in. The admin client still builds its usual `client_credentials` request, and a request filter on the HTTP client (`ClientAssertionFilter`) rewrites it on the way out. For requests to the token and logout endpoints, it does this:

```java
String clientAssertion = clientAssertionProvider.getClientAssertion();
clientAuthenticationForm.remove("client_id");
clientAuthenticationForm.remove("client_secret");
clientAuthenticationForm.putSingle("client_assertion_type", CLIENT_ASSERTION_TYPE);
clientAuthenticationForm.putSingle("client_assertion", clientAssertion);
requestContext.getHeaders().remove(HttpHeaders.AUTHORIZATION);
```

The filter is registered with a priority that runs after the admin client's own Basic auth filter, so the header it removes is already there when it runs. Doing it at the HTTP layer keeps the rest of the CLI unaware of how it authenticated.

The token file is read again for every token request and never cached (`FileClientAssertionProvider`). That matters because the kubelet replaces the file while the pod runs. We watched it every 30 seconds with a 600 second token, and a new token appeared exactly 480 seconds after the previous one, which is 80% of its lifetime:

![The kubelet writing a new token at 480 seconds](keycloak-config-cli-kubernetes-service-account-tokens/terminal-rotation.png)

Access tokens in the master realm live for 60 seconds by default, so a long import asks for new ones along the way. Each of those requests picks up whatever is in the file at that moment.

There was one small problem with older images. Admin clients before 26.0.4 refuse `client_credentials` without a client secret, so the CLI failed at startup in the images for Keycloak 21 to 26.0. The fix, which will be in the next release, passes a placeholder secret to the admin client, and the filter removes it before the request leaves.

## Where it breaks

The most likely mistake is using the token every pod already has at `/var/run/secrets/kubernetes.io/serviceaccount/token`. Its audience is the API server, so Keycloak refuses it. A projected token with the wrong audience fails the same way. Both come back from Keycloak as `Invalid token audience`.

The CLI doesn't show that reason. With the availability check enabled, it treats the failed login as Keycloak being unavailable, retries for 120 seconds, and then reports `HTTP 400 Bad Request`. To see what Keycloak actually said, call the token endpoint with the same token yourself:

![The CLI's error next to Keycloak's answer](keycloak-config-cli-kubernetes-service-account-tokens/terminal-failures.png)

The Keycloak events show the failed logins as `invalid_client_credentials`, together with the issuer and subject of the token, which at least tells you which service account tried.

The other thing to check is whether Keycloak can reach the cluster's keys. Inside the cluster this works out of the box. If Keycloak runs outside the cluster, it can't use its own service account token and may not be able to reach `kubernetes.default.svc.cluster.local` at all. Since 26.8 the identity provider has an [issuer discovery URL](https://www.keycloak.org/docs/latest/server_admin/index.html#_identity_broker_kubernetes) setting for that case, and it logs a warning when it can't load the keys.

Ordinary "Signed JWT" clients don't work with a static file. Keycloak expects a new `jti` for every request, so whatever writes the file has to produce a fresh assertion each time. The file-based setup only fits sources like Kubernetes where Keycloak allows reuse.

Kubernetes isn't the only possible source. The token file is read through a small interface (`ClientAssertionProvider`), so other sources can be added. SPIFFE JWT-SVIDs are the obvious next one, and Keycloak already has a SPIFFE identity provider in preview.
