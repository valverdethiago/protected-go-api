# Backend Engineering Challenge — Protected API

Build a single HTTP service that exposes one endpoint, validates OAuth2 bearer tokens issued by a real OpenID Connect provider, and returns data enriched from a public upstream API.

## The Task

Implement a single endpoint:

**`GET /posts`** — requires `Authorization: Bearer <jwt>`. Returns the first 20 posts from JSONPlaceholder, each enriched with the author's name and email.

Response shape:

```json
[
  {
    "id": 1,
    "title": "sunt aut facere repellat provident...",
    "body": "quia et suscipit...",
    "author": {
      "name": "Leanne Graham",
      "email": "Sincere@april.biz"
    }
  }
]
```
---

## Auth Provider: Duende IdentityServer (public demo)

Duende runs a public OpenID Connect / OAuth2 demo server at `https://demo.duendesoftware.com`.

- **Issuer:** `https://demo.duendesoftware.com`
- **Discovery document:** `https://demo.duendesoftware.com/.well-known/openid-configuration`
- **Token endpoint:** `https://demo.duendesoftware.com/connect/token`

Access tokens are RS256-signed JWTs. The JWKS URI is published in the discovery document.

### Obtaining a token for testing

```bash
curl -X POST 'https://demo.duendesoftware.com/connect/token' \
  -H 'Content-Type: application/x-www-form-urlencoded' \
  -d 'client_id=m2m&client_secret=secret&grant_type=client_credentials&scope=api'
```

Use the returned `access_token` as the bearer token when calling your service.

Two pre-provisioned clients are available; both have `client_secret` = `secret` and scope = `api`:

| Client ID   | Token lifetime |
| ----------- | -------------- |
| `m2m`       | 1 hour         |
| `m2m.short` | 75 seconds     |

Use `m2m` for most of your development. Use `m2m.short` for verification as needed.

---

## Upstream: JSONPlaceholder

A public fake-data API. No auth, no rate limit.

- `GET https://jsonplaceholder.typicode.com/posts` — 100 posts, each with a `userId`
- `GET https://jsonplaceholder.typicode.com/users/{id}` — single user

How you fetch the data you need is up to you.

---

## The JWKS Constraint

**You may use any well-known JWT verification library** (`PyJWT`, `jsonwebtoken`, `jose`, `nimbus-jose-jwt`, `golang-jwt`, and similar). Use your library to parse tokens, verify signatures.

Rule of thumb: if the library method takes an issuer URL and handles keys behind the scenes, it is not allowed. If the library method takes a _key_ you fetched yourself, it is allowed.



