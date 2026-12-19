# bluebird

A Helm chart for [Bluebird](https://github.com/zimmertr/bluebird), a map-based weather window finder for hikers and mountaineers, live at [bluebirdforecast.com](https://bluebirdforecast.com).

By default the chart deploys a **Deployment** + **Service** and a **PostgreSQL** database with PostGIS for the app's shared cache, which the [CloudNativePG](https://cloudnative-pg.io) operator runs, so the operator must already be installed. With `database.enabled=false` the chart runs on any standard Kubernetes cluster with no extra operators, and the app works without the cache. **Argo Rollouts** (canary / blue-green) and **Istio** ingress are entirely opt-in.

Every instance is **release-scoped**: all selectors key on `app.kubernetes.io/instance`, so a stable release and any number of per-PR preview releases can safely coexist in a single namespace.

## Quick start

```bash
helm install bluebird oci://ghcr.io/zimmertr/bluebird-helm --version <version> --set database.enabled=false
kubectl port-forward svc/bluebird 8080:8000   # then open http://localhost:8080
```

Drop `--set database.enabled=false` on a cluster that runs the CloudNativePG operator.

## Consuming via GitOps

### kustomize

```yaml
# kustomization.yml
namespace: bluebird-system
helmCharts:
  - name: bluebird-helm
    repo: oci://ghcr.io/zimmertr
    version: <version>
    releaseName: bluebird
    valuesFile: values.yml
```

### Argo CD ApplicationSet (PR previews)

```yaml
sources:
  - repoURL: oci://ghcr.io/zimmertr/bluebird-helm
    chart: bluebird-helm
    targetRevision: <version>
    helm:
      releaseName: bluebird-pr-{{ .number }}
      valueFiles: [$values/public/bluebird/values.yml]
      parameters:
        - { name: image.name, value: ghcr.io/zimmertr/bluebird-pr }
        - { name: image.tag,  value: "pr-{{ .number }}-{{ .head_sha }}" }
        - { name: replicas,   value: "1" }
        - { name: strategy,   value: RollingUpdate }
        - { name: ingress.hosts[0], value: "pr-{{ .number }}.ganymede.sol.milkyway" }
        # Read the stable release's database rather than run one per PR.
        - { name: database.enabled,        value: "false" }
        - { name: database.existingSecret, value: bluebird-database-preview }
        - { name: database.readOnly,       value: "true" }
```

## Deployment strategy

`useRollout` selects the workload kind; `strategy` selects the matching values block (`rollingUpdate` / `canary` / `blueGreen`) becomes the workload's `spec.strategy` **verbatim**:

| `useRollout` | `strategy` | Rendered kind | Strategy block |
|---|---|---|---|
| `false` (default) | `RollingUpdate` (default) | `Deployment` | `rollingUpdate` (optional; unset = API defaults) |
| `false` | `Recreate` | `Deployment` | None |
| `true` | `Canary` | Argo `Rollout` | `canary`: the full [Rollout canary spec](https://argo-rollouts.readthedocs.io/en/stable/features/specification/) |
| `true` | `BlueGreen` | Argo `Rollout` | `blueGreen`: the full Rollout blue-green spec |

The `canary` / `blueGreen` blocks are tpl-rendered, so the shipped defaults (service names, `role:` pod metadata) track the release name and per-PR preview releases keep working; overrides follow normal Helm coalescing (maps deep-merge, lists like `steps` replace wholesale). `Canary`/`BlueGreen` also render a second `-canary` Service whose name follows `canaryService`/`previewService`.

The defaults deliberately stop at what works on any cluster: a bare `strategy: Canary` progresses by ReplicaSet-ratio weighting. Everything environment-specific is opt-in through the same verbatim block, e.g. Istio traffic shifting against the chart's VirtualService (requires `ingress.enabled: true`):

```yaml
canary:
  dynamicStableScale: true
  trafficRouting:
    istio:
      virtualService:
        name: '{{ include "bluebird.fullname" . }}'
        routes: ['{{ include "bluebird.fullname" . }}-stable']
```

`analysis`, `experiment` steps, `managedRoutes`, plural `virtualServices`, `pingPong`, ...: any upstream field works the same way. Referenced `AnalysisTemplate`s are not rendered by this chart; deploy them alongside it.

> **Behavior change vs 0.4.x:** probes now default to `GET /healthz` instead of `GET /`, and a Rollout requires `useRollout: true` rather than being implied by `strategy: Canary`.

> **Breaking change vs 0.1.x:** `canary.trafficRouting` is no longer a boolean (nor a default). Supply the verbatim `trafficRouting` map above to keep the previous `true` behavior. `canary.dynamicStableScale` is likewise no longer defaulted on. The default image tag is now the chart `appVersion` instead of `latest`, which the image repo never publishes.

## Values

| Key | Default | Description |
|---|---|---|
| `nameOverride` | `""` | Override `app.kubernetes.io/name` (default `bluebird`) |
| `fullnameOverride` | `""` | Override resource name base (default: release name) |
| `commonLabels` / `commonAnnotations` | `{}` | Merged onto every resource |
| `replicas` | `1` | Replica count. **Omitted from the rendered manifest entirely when `autoscaling.enabled`**, so a GitOps controller cannot fight the HPA over `spec.replicas`; `autoscaling.minReplicas` is the floor instead |
| `image.name` | `ghcr.io/zimmertr/bluebird` | Image repository |
| `image.tag` | `""` → chart `appVersion` | Image tag (the repo publishes SemVer only, no `latest`) |
| `image.pullPolicy` | `IfNotPresent` | Image pull policy |
| `imagePullSecrets` | `[]` | Image pull secrets |
| `containerPort` | `8000` | Container port |
| `metrics.port` | `9464` | The app's Prometheus metrics server. One value drives the `METRICS_PORT` env, the `metrics` containerPort, and the port the PodMonitor scrapes, so they cannot drift apart; `0` disables the server and removes the port. Deliberately never added to the Service, so the metrics surface is unreachable through anything that routes Service ports (the gateway included) |
| `metrics.podMonitor.enabled` | `false` | Render a `monitoring.coreos.com/v1` PodMonitor scraping the pod port directly. Off by default because the prometheus-operator CRDs must exist first. The pods' `role` label (`stable`/`canary`, from the Rollout metadata) is copied onto every series so the two revisions' metrics are separable |
| `extraEnv` | the app's env surface at its baked-in defaults | Container env vars. Ships fully populated as documentation-that-deploys: every tunable the app reads, at the value it would use anyway, except `METRICS_PORT`, which is first-class as `metrics.port` because two other rendered facts hang off it, and `DATABASE_URL` and `DATABASE_READ_ONLY`, which come from the `database` values below so an `extraEnv` override cannot drop them. Helm replaces lists wholesale, so an override must supply the complete list it wants (see below) |
| `resources` | CPU request `250m`, memory `512Mi`/`2Gi` | Container resource requests/limits. Sized from cgroup measurements against production; **no CPU limit** by design, since CFS throttling costs tail latency on a latency-sensitive async service for no benefit. The memory request covers the resident national wildfire-perimeter snapshot the app holds from 0.44 onward (measured 225-253Mi steady across three replicas, 2026-08; the snapshot grows with the national fire count, so the request holds roughly twice that for fire season) |
| `podSecurityContext` | `runAsNonRoot`, uid/gid `10001`, `seccompProfile: RuntimeDefault` | Pod-level security context, asserting what the image already provides |
| `securityContext` | `allowPrivilegeEscalation: false`, `readOnlyRootFilesystem: true`, `capabilities.drop: [ALL]` | Container-level security context. The read-only root needs no writable volume: the app writes nothing to disk |
| `autoscaling.enabled` | `false` | Render a HorizontalPodAutoscaler targeting the rendered workload kind (`Rollout` or `Deployment`) |
| `autoscaling.minReplicas` / `maxReplicas` | `3` / `10` | Bounds. `minReplicas` replaces `replicas` as the floor when enabled |
| `autoscaling.metrics` | CPU at `70%` utilization | Upstream `spec.metrics` verbatim. CPU because it is the only metric available without a custom-metrics adapter, and a real signal here: static SPA serving is CPU-bound |
| `autoscaling.behavior` | `{}` | Upstream `spec.behavior` verbatim |
| `podDisruptionBudget.enabled` | `false` | Render a PodDisruptionBudget selecting this release's pods |
| `podDisruptionBudget.minAvailable` | `50%` | PDB percentages round **up**, so at 3 replicas this keeps 2 pods; `maxUnavailable: 50%` would instead permit 2 disruptions and leave 1 |
| `podDisruptionBudget.maxUnavailable` | `""` | Alternative to `minAvailable`; set one, blank the other |
| `topologySpreadConstraints` | `[]` | Upstream `spec.topologySpreadConstraints` verbatim, except `labelSelector`, which the chart injects to match its own pods |
| `probes.liveness` / `probes.readiness` | `GET /healthz :8000` | Probe definitions |
| `probes.startup.enabled` | `true` | Enable the startup probe |
| `probes.startup` | `GET /healthz :8000`, `failureThreshold: 30` | Startup probe definition |
| `useRollout` | `false` | Render an Argo `Rollout` instead of a `Deployment` |
| `progressDeadlineSeconds` | *unset* | Deployment and Rollout; unset = the API default of 600s |
| `progressDeadlineAbort` | `false` | Rollout only. Exceeding the deadline otherwise marks it Degraded but never rolls back |
| `strategy` | `RollingUpdate` | `RollingUpdate` \| `Recreate` \| `Canary` \| `BlueGreen`: selects which block below applies |
| `rollingUpdate` | *unset* | Optional Deployment `spec.strategy.rollingUpdate`, verbatim (`maxSurge`/`maxUnavailable`); unset = API defaults |
| `canary` | services, `role:` pod metadata, steps `33 → 66 → 100` | Rollout `spec.strategy.canary`, verbatim + tpl-rendered: any upstream field works (`trafficRouting`, `analysis`, `stableMetadata`, ...) |
| `blueGreen` | services | Rollout `spec.strategy.blueGreen`, verbatim + tpl-rendered |
| `podAnnotations` / `podLabels` | `{}` | Extra pod metadata |
| `nodeSelector` / `tolerations` / `affinity` | `{}` / `[]` / `{}` | Scheduling |
| `service.type` | `ClusterIP` | Service type |
| `service.port` / `service.targetPort` | `8000` | Service ports |
| `ingress.enabled` | `false` | Render Istio `Gateway` + `VirtualService` |
| `ingress.gatewaySelector` | `{istio: gateway}` | Istio ingress workload selector |
| `ingress.hosts` | `[chart-example.local]` | Gateway/VirtualService hosts |
| `ingress.port` | `80` | HTTP listener port |
| `ingress.httpsRedirect` | `false` | Redirect `:80` → `:443` |
| `ingress.tls.enabled` / `ingress.tls.credentialName` | `false` / `""` | Terminate TLS on `:443` |
| `ingress.mesh` | `true` | Attach the in-mesh gateway + internal host to the VS |
| `ingress.publicApiPrefixes` | the SPA's own surface + `/api/version` | The `/api` prefixes the public gateway forwards with no conditions, least privilege (bluebird#240). Any other path under `/api/` answers the app's own JSON `404` at the edge, so a new endpoint is internal until published here. That includes the slash after `api` written as `%2F`, in either case: the gateway compares paths as literal text and does not decode it, while the pod does (bluebird#620). That answer carries the app's `error` object (`not_found`, not retryable) and its security headers, copied from the app. The analyze routes are not on this list; `ingress.keyedApiPrefixes` publishes them. Non-API paths (the SPA, `/docs`) are never filtered; in-cluster callers (the Rollouts `api-test` probe, port-forwarded development) bypass the gateway and see everything |
| `ingress.keyedApiPrefixes` | `["/api/analyze"]` | The `/api` prefixes the public gateway forwards **only when the request carries an `X-Open-Meteo-Key` header** (bluebird#317). One analyze request can spend thousands of weighted Open-Meteo calls, and the app sends a keyed one to Open-Meteo's customer hosts, so it spends the caller's quota instead of the pod's. Without the header the request gets the same JSON `404`, before the pod spends anything. A browser's CORS preflight for these prefixes (`OPTIONS` with `Origin` and `Access-Control-Request-Method`) is forwarded without the header, because a preflight cannot carry it, and the pod's CORS middleware answers it without reaching a route. The gateway checks only that the header is non-empty; whether the key works is Open-Meteo's answer, returned as a `401`. An empty list takes the analyze routes off the public gateway, which is the feature's off switch |
| `ingress.publishFullApi` | `false` | Skip the allowlist and publish the whole `/api` surface. Preview environments set `true`: their hosts resolve only on the LAN |
| `ingress.tunnel.peerRegex` | `""` (off) | For a gateway that a Cloudflare Tunnel shares with another path, such as its LAN address (bluebird#631). The app keys its rate limits on `CF-Connecting-IP`, which only Cloudflare overwrites, so a caller that reaches the gateway without passing the tunnel could set it to any address. When set, the gateway keeps that header only on a request whose peer matches this RE2 pattern, and removes it from every other request, so the app counts it under the address the gateway saw. The peer is the last `X-Forwarded-For` hop, which the gateway appends itself after anything the client sent; the pattern must match one address and nothing longer (no unbounded `.*`). Each forwarding route then renders as a pair: the usual name for the tunnel, and an `-off-tunnel` twin that removes the header. Rollouts weights only the routes `trafficRouting` names, so list the twins there too if the other path should follow a canary. Leave it empty without a tunnel |
| `database.enabled` | `true` | Run a PostgreSQL database with PostGIS for the app's shared cache (bluebird#760): every OpenStreetMap peak, lake, trailhead and crag, the overlay snapshots, and the counters behind the rate limits, shared by every pod. Needs the CloudNativePG operator. Off, the app searches Overpass and keeps its snapshots and counters per pod |
| `database.existingSecret` | `""` | For a release that reads another release's database instead of running its own, like a PR preview: a Secret whose `uri` key is the connection string. Read only while `database.enabled` is `false` |
| `database.readOnly` | `false` | Read the cache without writing it: no migrations, no refreshes, counters per pod. For a login that can only read |
| `database.*` | PostgreSQL `19`, PostGIS `3.7`, three instances, `10Gi` each, a PDB, no superuser, `max_connections` `200` | Everything else under `database` is the CloudNativePG [`cluster` chart's values](https://github.com/cloudnative-pg/charts/tree/main/charts/cluster), passed through. Three instances because every search reads it: a drain or a failed instance hands over to a standby in seconds. 200 connections so ten replicas at `DATABASE_POOL_MAX` and the PR previews fit with room |
| `fill.enabled` | `true` | Render the planet fill's CronJob while `database.enabled` is `true`. It builds the places table from the OpenStreetMap planet file once per rules version: a daily check that most days exits in seconds, and a fill that downloads about 95 GB and took about 80 minutes to reach the load on a six-core worker, 24 of them the download at 62 MiB/s (2026-10-20) |
| `fill.image.name` / `fill.image.tag` | `ghcr.io/zimmertr/bluebird-fill` / `""` → chart `appVersion` | The fill image, released with the app at the same version |
| `fill.schedule` | `17 9 * * *` | When the daily check runs |
| `fill.scratch.size` / `fill.scratch.storageClass` | `120Gi` / `""` (cluster default) | The fill's working space, an ephemeral volume created with its pod and deleted with it. Room for the planet and about 10% more |
| `fill.resources` | memory `5Gi`/`6Gi`, CPU request `500m` | Measured on the first planet fill, 2026-10-20: `osmium getid` peaked at 4,431 MiB and the container at 4,489 MiB. The request sits 500 MiB over that peak, because `getid` sizes its index by OpenStreetMap's highest ids, which only grow, and a fill over its request is the first a node short of memory evicts; the limit leaves 1 GiB above the request |
| `fill.activeDeadlineSeconds` | `43200` | A fill still running after 12 hours has stalled |
| `fill.extraEnv` | `[]` | Extra env for the fill: `PLANET_URL`, `REPLICATION_URL`, or `FORCE_FILL=true` to rebuild a current table |
| `experiment.enabled` | `false` | Header-matched (`experiment: true`) route |
| `experiment.host` | `""` | Destination for the experiment route (default: `-canary` service) |

## Environment variables

The default `extraEnv` declares every env var the app reads, at the app's own
baked-in defaults, so the chart is the one place to discover what can be
tuned. Deploying the defaults unchanged is a no-op for behavior.

| Variable | Default | Meaning |
|---|---|---|
| `LOG_LEVEL` | `WARNING` | Log verbosity: `TRACE`, `DEBUG`, `INFO`, `WARNING`, `ERROR`, `CRITICAL` |
| `RATE_LIMIT_ANALYZE_PER_MINUTE` | `12` | Per-client-address analyze requests per minute, shared by `POST /api/analyze` and `/api/analyze/stream`; `0` disables |
| `RATE_LIMIT_ANALYZE_BURST` | `6` | Analyze requests an idle client may send back-to-back |
| `RATE_LIMIT_DESTINATIONS_PER_MINUTE` | `30` | Per-client-address `POST /api/destinations` requests per minute, its own bucket; `0` disables |
| `RATE_LIMIT_DESTINATIONS_BURST` | `10` | Destinations requests an idle client may send back-to-back |
| `RATE_LIMIT_GEOCODE_PER_MINUTE` | `10` | Per-client-address `GET /api/geocode` requests per minute; `0` disables. With the burst, sized so one address books the Nominatim gate no faster than it serves |
| `RATE_LIMIT_GEOCODE_BURST` | `3` | Geocode requests an idle client may send back-to-back |
| `RATE_LIMIT_WILDFIRES_PER_MINUTE` | `90` | Per-client-address `GET /api/wildfires` requests per minute; `0` disables. The loosest bucket: it answers from a snapshot the pod already holds and reaches no upstream, and the map overlay refetches on every pan |
| `RATE_LIMIT_WILDFIRES_BURST` | `30` | Wildfire requests an idle client may send back-to-back |
| `WILDFIRE_CACHE_TTL_S` | `600` | How long a fetched national wildfire-perimeter snapshot counts as current. Past it the snapshot is still served, with a refresh running behind the request |
| `WILDFIRE_RETRY_AFTER_FAILURE_S` | `60` | How long a failed refresh suppresses the next attempt, so an upstream outage does not turn every request into its own retry |
| `RATE_LIMIT_FIRE_ACTIVITY_PER_MINUTE` | `90` | Per-client-address `GET /api/fire-activity` requests per minute; `0` disables. As loose as the wildfire bucket and for the same reason: it answers from a snapshot the pod already holds and reaches no upstream, and the map layer refetches on every pan. A bucket of its own, so a reader with the perimeters and the detections both on spends neither's budget twice |
| `RATE_LIMIT_FIRE_ACTIVITY_BURST` | `30` | Fire activity requests an idle client may send back-to-back |
| `RATE_LIMIT_SMOKE_PER_MINUTE` | `90` | Per-client-address `GET /api/smoke` requests per minute; `0` disables. As loose as the wildfire bucket and for the same reason: it answers from a snapshot the pod already holds and reaches no upstream |
| `RATE_LIMIT_SMOKE_BURST` | `30` | Smoke requests an idle client may send back-to-back |
| `SMOKE_CACHE_TTL_S` | `1800` | How long a fetched NOAA HMS smoke analysis counts as current. Longer than the wildfire TTL because HMS publishes about twice a day, so this bounds how soon a new pass is seen rather than how stale the answer is. Past it the snapshot is still served, with a refresh running behind the request |
| `SMOKE_RETRY_AFTER_FAILURE_S` | `60` | How long a failed smoke refresh suppresses the next attempt. Same contract as the wildfire twin above |
| `RATE_LIMIT_AVALANCHE_PER_MINUTE` | `90` | Per-client-address `GET /api/avalanche` requests per minute; `0` disables. As loose as the wildfire bucket and for the same reason: it answers from a snapshot the pod already holds and reaches no upstream |
| `RATE_LIMIT_AVALANCHE_BURST` | `30` | Avalanche danger requests an idle client may send back-to-back |
| `AVALANCHE_CACHE_TTL_S` | `300` | How long a fetched copy of avalanche.org's zones counts as current. A center's ratings end the minute its next ones start, so this bounds how long its zones stand unrated in between. Past it the snapshot is still served, with a refresh running behind the request |
| `AVALANCHE_RETRY_AFTER_FAILURE_S` | `60` | How long a failed avalanche refresh suppresses the next attempt. Same contract as the wildfire twin above |
| `RATE_LIMIT_CLOSURES_PER_MINUTE` | `90` | Per-client-address `GET /api/closures` requests per minute; `0` disables. As loose as the wildfire bucket and for the same reason: it answers from a snapshot the pod already holds and reaches no upstream, and the two closure overlays refetch on every pan |
| `RATE_LIMIT_CLOSURES_BURST` | `30` | Closure requests an idle client may send back-to-back |
| `CLOSURE_CACHE_TTL_S` | `1800` | How long a fetched Forest Service closure-order snapshot (Regions 3, 4 and 6) counts as current. Closure orders are edited by hand a few times a week, so a refresh every 30 minutes is eleven upstream queries the feed will not have changed between. Past it the snapshot is still served, with a refresh running behind the request |
| `CLOSURE_RETRY_AFTER_FAILURE_S` | `60` | How long a failed closure refresh suppresses the next attempt. Same contract as the wildfire twin above |
| `SNODAS_CACHE_TTL_S` | `3600` | How long a held SNODAS snow depth grid counts as current before the pod checks NSIDC for a newer day. NSIDC publishes one file a day, about 13:15 UTC, so a check is one `HEAD` and a download happens once a day. Past it the grid is still served, with the check running behind the request |
| `SNODAS_RETRY_AFTER_FAILURE_S` | `300` | How long a failed SNODAS fetch suppresses the next attempt. Longer than the wildfire and smoke twins because a fetch is a 6 to 48 MB tar, not a small file |
| `RATE_LIMIT_LANDMARKS_PER_MINUTE` | `90` | Per-client-address `GET /api/landmarks` requests per minute; `0` disables. As loose as the wildfire bucket: the map's trailhead and crag markers refetch on every pan, and the database answers them with no upstream |
| `RATE_LIMIT_LANDMARKS_BURST` | `30` | Landmark requests an idle client may send back-to-back |
| `RATE_LIMIT_SNOW_DEPTH_PER_MINUTE` | `30` | Per-client-address `POST /api/snow-depth` requests per minute; `0` disables. The app asks once per analysis, and the database answers it with no upstream |
| `RATE_LIMIT_SNOW_DEPTH_BURST` | `10` | Snow depth requests an idle client may send back-to-back |
| `RATE_LIMIT_REPORTS_PER_MINUTE` | `30` | Per-client-address `POST /api/reports` requests per minute; `0` disables. The app sends one per analysis and one per map load, and a report reaches nothing but a counter, so this only has to stop a script |
| `RATE_LIMIT_REPORTS_BURST` | `10` | Reports an idle client may send back-to-back |
| `OPEN_METEO_MIRRORS` | `""` | This deployment's own copies of Open-Meteo, as comma-separated https origins. `/api/capabilities` publishes them ahead of Open-Meteo's public hosts, the browser asks them first, and the page's `connect-src` allows them. Empty is the public hosts alone |
| `SERVICE_WORKER` | `""` | Empty keeps a service worker that serves the last page while the pod cannot be reached; `false` (or `0`, `no`, `off`) removes it from every browser on its next load |
| `DATABASE_POOL_MAX` | `10` | Database connections each pod may hold. A pod opens them only as it needs them; each refresh holds one for as long as it runs |
| `UPSTREAM_CONCURRENCY_WEATHER` | `4` | In-flight Open-Meteo weather batches per pod, across all concurrent analyses (fairness knob; the weighted budgets are the rate protection) |
| `UPSTREAM_CONCURRENCY_AQI` | `4` | Same cap for the air-quality API |
| `UPSTREAM_WEIGHT_PER_MINUTE_WEATHER` | `550` | Open-Meteo weather spend in weighted calls per minute (one batched location = one call), for the whole deployment while the database is up, since every pod leaves from the one address Open-Meteo counts. Without the database it is each pod's, the full safe rate on **every** pod rather than a per-replica share, because one analysis runs end to end on one pod and must cover its whole fan-out. `0` disables pacing, which fails analyses rather than slowing them |
| `UPSTREAM_WEIGHT_PER_MINUTE_AQI` | `550` | Same budget for the air-quality API, metered separately |
| `UPSTREAM_WEIGHT_MAX_WAIT_S` | `120` | A paced batch that would wait longer than this sheds with a 503 |
| `UPSTREAM_CONCURRENCY_OVERPASS` | `2` | In-flight Overpass queries per pod |
| `NOMINATIM_MIN_INTERVAL_MS` | `1200` | Minimum spacing between Nominatim calls across every pod while the database is up: 50 a minute, under Nominatim's absolute ~1 req/s |
| `NOMINATIM_POD_MIN_INTERVAL_MS` | `10000` | The same spacing per pod, for when the database is not: 10 replicas at 10s stay under the same ~1 req/s |
| `UPSTREAM_BUDGET_WAIT_S` | `30` | Queue bound on a saturated upstream budget before shedding with a 503 |

Per-client limits, the Nominatim gate and the Open-Meteo weighted budgets
are shared by every pod while the database is up. Without it they are per
pod, so the effective ceiling is roughly the value times the current replica
count, a range rather than a fixed number once `autoscaling` is enabled. Full semantics live in the app repo:
[docs/CONFIGURATION.md](https://github.com/zimmertr/bluebird/blob/main/docs/CONFIGURATION.md) and
[docs/TRAFFIC.md](https://github.com/zimmertr/bluebird/blob/main/docs/TRAFFIC.md).

Because Helm replaces lists, overriding `extraEnv` replaces this whole set, so
restate every variable you still want declared (dropping one only reverts the
app to that same baked-in default, so the risk is documentation drift, not
behavior drift).

## License

The chart's templates are GPL-3.0-only, as the repository's
[LICENSE](https://github.com/zimmertr/bluebird-helm/blob/main/LICENSE) states.
The chart is a separate work from the image it installs: `ghcr.io/zimmertr/bluebird` is
under the [PolyForm Noncommercial License 1.0.0](https://github.com/zimmertr/bluebird/blob/main/LICENSE),
which permits noncommercial use only.
