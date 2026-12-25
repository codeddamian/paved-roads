# ADR-0004: Use the Gateway API with Envoy Gateway (not Ingress) for traffic into the cluster
Status: Accepted   Date: 2026-12-25 (records the decision made and built 2026-12-18/19)

## Context
Services in the cluster need a way in from outside (first `hello`, then the shop). The entry point is shared by every
team, so it must be owned by the platform: which ports are open, which certificates are served, and who may attach
routes. Teams still need to publish their own hostnames and paths without a ticket to the platform team. The design
has to work on kind now and on EKS later, where every extra entry point means an extra paid load balancer.
The long-standing default, Ingress with the community ingress-nginx controller, was retired in 2026, and the Ingress
API itself is frozen.

## Decision
Use the **Gateway API** (the Kubernetes successor to Ingress), implemented by **Envoy Gateway**:
- Installed by Argo CD in the `platform` project: Helm chart `gateway-helm` **v1.10.1** from the OCI registry
  `docker.io/envoyproxy` (pinned; bundles Gateway API v1.6.1). Its CRDs are about 4 MB, so the app uses
  `ServerSideApply=true`.
- **Ownership split by object:**
  - `GatewayClass` `envoy`: platform.
  - `Gateway` `shared`: platform. HTTP on 80 and HTTPS on 443 with certificates from cert-manager. It accepts routes
    only from namespaces labelled `paved-road/tenant`.
  - `HTTPRoute`: app teams, in their own namespace (`hello.localhost`, `shop.localhost`).
- **Teams can't open their own front door:** the `tenants` AppProject blacklists the `Gateway` kind. This was tested
  with a fake team app: Argo CD refused with *"Gateway is not permitted in project tenants"*, and nothing was created.
- The Gateway objects live in a separate app (`gateway-config`, sync wave 1, with retries), because Argo CD doesn't
  wait for a child app's CRDs to exist.
- On kind, an `EnvoyProxy` resource pins Envoy to the control-plane node with `hostPort` 80/443 (mapped to the Mac's
  `localhost`), `replicas: 1` and `Recreate`. On EKS only this part changes: an AWS load balancer goes in front, and
  the Gateway and HTTPRoutes stay the same.

## Alternatives considered
- **Ingress + ingress-nginx:** the most familiar option, with lots of examples. Rejected: the community controller
  was retired in 2026, and one Ingress object mixes platform concerns (TLS, listeners) with team concerns (paths), so
  ownership can't be split cleanly. Advanced features hide in controller-specific annotations.
- **Other Ingress controllers (Traefik, HAProxy):** still maintained, but the same frozen API and annotation sprawl.
- **AWS Load Balancer Controller with one ALB per Ingress:** native on EKS, but it doesn't work on kind, ties routing to
  AWS, and each team's Ingress can create another paid load balancer.
- **A service mesh ingress (Istio):** powerful (mTLS, traffic splitting), but it brings a whole mesh to operate. Too
  much now; Gateway API is also the API that meshes are moving to, so this choice doesn't block one later.
- **Other Gateway API implementations (NGINX Gateway Fabric, Cilium, Kong, Traefik):** all valid, because the HTTPRoutes
  are portable. Envoy Gateway was chosen because it is the Envoy project's own, vendor-neutral, CNCF implementation,
  installs as one Helm chart, and keeps Envoy's features (rate limiting, auth, retries) behind standard objects.

## Consequences
- **Good:**
  - A clear split of responsibilities: the platform owns entry points and certificates, and teams self-serve routes
    in their own namespace.
  - The guard rail is tested, not just written (the escape test is in the README).
  - HTTPS for every route from one shared listener with cert-manager.
  - The same HTTPRoutes will work on EKS, and the routing isn't tied to one vendor.
  - No surprise load balancers: one Gateway, one entry point.
- **Bad:**
  - More moving parts than a single Ingress controller: three kinds of object plus EnvoyProxy, and very large CRDs
    (needing Server-Side Apply and a two-app ordering trick).
  - On kind, one Envoy pod on `hostPort` is a single point of failure, and updates use `Recreate` (a short outage).
    On EKS: several replicas behind a load balancer.
  - Fewer tutorials and Stack Overflow answers than for Ingress; some advanced features still use Envoy Gateway's own
    policy CRDs.
  - Envoy listens on 10080/10443 inside the pod (non-root ports), which surprises people when debugging.
