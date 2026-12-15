# centrifuge-api-v4-routes

Stable staging, production, and rollback ClusterIP Services that select Query Pods by
`api-v4.centrifuge.io/query-id`. Optional Traefik Ingress on the public hostnames
reuses existing TLS secrets and sets CORS and CSP at the edge.

| Path | CORS | CSP |
| --- | --- | --- |
| `/graphql` | Registrable-domain regexes for `centrifuge.io`, `centrifugelabs.io`, and `centrifugescan.io`; `centrifuge-kf.workers.dev` previews and `*-launchpad-nightly.kf-dev.workers.dev` previews; `localhost:3000` and `localhost:3003` | `default-src 'none'` (JSON API) |
| `/` (Ruru) | none | `default-src 'self'` with `script-src 'unsafe-inline'` for Ruru startup |

`ingress.stripVersionPrefix` adds a `stripPrefixRegex` Middleware and a versioned
path. The Middleware removes the version segment and sets `X-Forwarded-Prefix`,
so the Query prints the versioned asset and endpoint paths. A versioned request
then maps to the unversioned path at the origin: `/vN/` to `/`, and
`/vN/graphql` to `/graphql`. The load balancer on the public hostname sends the
versioned path to this Environment.

Ingress starts disabled per role until GitOps enables it after the matching route Service
is Ready. Rollback Services have no Ingress.
