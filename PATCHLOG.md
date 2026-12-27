# Patchlog: `base-template`

This file lists, for every version published in `.deploy/`:

- the features added and the bugs fixed,
- the changes to the `values.yaml` structure,
- how to migrate from the previous published version.

Each version has a full example values file in [`templates/`](templates/)
(`templates/values-<version>.yaml`). The template for the current version is
[`values.template.yaml`](values.template.yaml).

Only versions with an archive in `.deploy/` are documented. Versions that were never
published there (0.1.x, 0.2.0 to 0.2.21, 0.3.6, 0.3.7, 0.5.0 to 0.5.2, 0.5.4 to 0.5.7,
0.6.2) are skipped. A migration section always starts from the previous **published**
version.

## Contents

- [Summary](#summary)
- [Known issues in the current version (0.10.0)](#known-issues-in-the-current-version-0100)
- [Recommended upgrade path](#recommended-upgrade-path)
- [Version details](#version-details), newest first
- [Appendix: 0.2.22 baseline `values.yaml`](#appendix-0222-baseline-valuesyaml)

## Summary

Status: **OK** = usable; **Partial** = renders, but the new feature of that version is broken;
**Broken** = `helm template` fails.

| Version | Date | Status | Main change | `values.yaml` change |
|---|---|---|---|---|
| [0.10.0](#0100) | 2026-12-27 | OK | Several ingresses, any Traefik middleware, custom paths | **Breaking**: `ingress` → `ingresses`; `middlewares` rendered as-is (`traefik.io/v1alpha1`); added `paths.<k>.path` / `.pathType` |
| [0.9.0](#090) | 2026-12-26 | OK | Bug fixes, middlewares attached to the ingress | added `ingress.middlewares`; `hostPath[].readOnly: false` now works |
| [0.8.0](#080) | 2026-12-26 | OK | TCP ingress with TLS, deployment `strategy` | added `tcpIngress`, `deployments.<d>.strategy` |
| [0.7.0](#070) | 2026-11-25 | OK | `hostAliases` | added `deployments.<d>.hostAliases` |
| [0.6.3](#063) | 2025-11-13 | OK | Several services per pod, ingress paths, basic-auth middleware | **Breaking**: `services`, `ingress.rules`; added `middlewares` |
| [0.6.1](#061) | 2025-11-13 | Partial | Ingress HTTPS redirect (broken) | added `ingress.httpsRedirect` |
| [0.6.0](#060) | 2025-03-04 | OK | Service port `name` and `nodePort` | added `services.<p>.ports.<port>.name` / `.nodePort` |
| [0.5.10](#0510) | 2024-08-24 | OK | Private registry pull secret | added `privateRegistry` |
| [0.5.9](#059) | 2024-04-28 | OK | DNS options | added `dnsConfig.options`; `dnsConfig.nameservers` now optional |
| [0.5.8](#058) | 2024-04-28 | OK | Pod `securityContext` fixed | container `securityContext` now breaks rendering |
| [0.5.3](#053) | 2024-04-28 | Partial | `securityContext`, configmap `subPath` | added `securityContext` (pod and container), `mountedConfigmaps…subPath` |
| [0.4.3](#043) | 2023-12-09 | OK | External ingress fixed | none (ships default values, see notes) |
| [0.4.2](#042) | 2023-12-09 | Partial | External ingress fix (Service apiVersion) | none |
| [0.4.1](#041) | 2023-12-09 | Partial | External ingress fix (namespace) | none |
| [0.4.0](#040) | 2023-12-09 | Partial | External ingress (broken) | added `externalIngress` |
| [0.3.11](#0311) | 2023-12-09 | OK | Multi-rule ingress fixed | none |
| [0.3.10](#0310) | 2023-12-09 | Broken with `ingress` | Partial fix | none |
| [0.3.9](#039) | 2023-12-09 | **Broken** | One TLS host per rule | none |
| [0.3.8](#038) | 2023-12-09 | OK | Multi-rule ingress | **Breaking**: `ingressTarget` → `ingress` |
| [0.3.5](#035) | 2023-11-27 | OK | hostPath `readOnly` fixed | none |
| [0.3.4](#034) | 2023-11-27 | OK | Container `command` | added `deployments.<d>.containers.<c>.command` |
| [0.3.3](#033) | 2023-11-27 | OK | hostPath usable | **Breaking** for `hostPath` (shape changed) |
| [0.3.2](#032) | 2023-11-27 | OK (hostPath unusable) | Fix of 0.3.1 | none |
| [0.3.1](#031) | 2023-11-27 | **Broken** | hostPath refactor | none |
| [0.3.0](#030) | 2023-11-27 | OK (hostPath unusable) | DNS settings, hostPath (broken) | added `dnsPolicy`, `dnsConfig`, `hostPath` |
| [0.2.22](#0222) | 2023-11-27 | OK | Baseline | see [appendix](#appendix-0222-baseline-valuesyaml) |

Dates come from the file timestamps inside each archive.

## Known issues in the current version (0.10.0)

1. **`persistentVolumes` and `hostPath` use one key for two lookups.** Container mounts read
   `persistentVolumes.<container key>` and pod volumes read
   `persistentVolumes.<deployment key>`. A volume is only complete when the container key
   equals the deployment key, as in the templates. Changing this would break existing
   values, so it is kept as is.
2. **`httpsRedirect` does not create its Middleware.** It references
   `<namespace>-redirect-to-https@kubernetescrd`, a Traefik Middleware that must already
   exist in the namespace (for example a `redirectScheme` Middleware named
   `redirect-to-https`).

The issues listed for 0.8.0 (container `securityContext`, `httpsRedirect` rendering,
several `externalIngress` entries, `hostPath[].readOnly: false`, unattached `middlewares`)
are fixed in [0.9.0](#090).

3. **Middlewares apply to a whole Ingress.** The `router.middlewares` annotation covers
   every rule and path of an Ingress. To give some paths other middlewares (for example
   webhooks without authentication), put them in another entry of `ingresses`.

## Recommended upgrade path

Skip the broken releases: 0.3.1, 0.3.9 and 0.3.10. Avoid 0.4.0 to 0.4.2 if you use
`externalIngress`. Steps marked with `*` need values changes.

```
0.2.22 → 0.3.2 → 0.3.5* → 0.3.11* → 0.4.3 → 0.5.10 → 0.6.1 → 0.6.3* → 0.8.0 → 0.9.0 → 0.10.0*
         DNS     hostPath  ingress   external security ports   services strategy  bug
                 command   map       ingress  registry         paths    TCP       fixes middlewares
```

You can jump straight to 0.10.0 from any version: apply every migration section marked
**Breaking** in order (0.3.3 if you use `hostPath`, 0.3.8, 0.5.8 if you use container `securityContext`,
0.6.3, 0.10.0).

## Version details

Path notation: `deployments.<d>` is a deployment key, `<c>` a container key, `<p>` a pod
key (the key used in `names`), `<s>` a service key.

### 0.10.0

*2026-12-27. Lets several services share one authentication proxy (Traefik ForwardAuth).*

**Breaking**
- `ingress` is replaced by `ingresses`, a map of Ingresses with the same shape. The
  Ingress name is `name`, or the key when `name` is unset. Middlewares are set per
  Ingress, so this is how some paths get other middlewares than the rest of the host.
- `ingresses.<i>.middlewares` takes both kinds of middleware: an entry containing `@` is
  added as-is (a middleware from another release or namespace, for example a shared
  oauth2-proxy ForwardAuth: `production-oauth2-proxy@kubernetescrd`); any other entry is a
  key of `middlewares`, as before.
- `middlewares.<key>` is rendered as-is as the Middleware `spec`, in `traefik.io/v1alpha1`
  instead of `traefik.containo.us/v1alpha1` (which Traefik v3 no longer serves). Any
  Traefik middleware can be created: `forwardAuth`, `errors`, `headers`... Before, only
  `basicAuth` was rendered and any other entry was ignored. The `basicAuth` values keep
  the same shape.
- The Traefik 1.x annotations are no longer rendered on Ingresses
  (`frontend-entry-points`, `redirect-entry-point`, `redirect-permanent`,
  `custom-response-headers`). Traefik 2 and later ignore them. Use `httpsRedirect` for the
  HTTPS redirect, and a `headers` middleware for response headers.

**Added**
- `paths.<k>.path` (default `/`) and `paths.<k>.pathType` (default `Prefix`) in the
  rules. Before, every path was `/`.

**`values.yaml` changes**

```yaml
middlewares:
  oauth:                                  # any Traefik middleware, rendered as-is
    forwardAuth:
      address: http://oauth2-proxy-http.production.svc.cluster.local/
      trustForwardHeader: true
      authResponseHeaders: [X-Auth-Request-User, X-Auth-Request-Email]

ingresses:                                # was `ingress`
  web:                                    # one entry per Ingress
    name: my-app                          # optional, defaults to the key
    httpsRedirect: true
    middlewares:
      - auth                              # key of `middlewares`
      - production-oauth2-proxy@kubernetescrd   # contains `@`: added as-is
    rules:
      www:
        subdomain: www
        paths:
          root:
            podName: app
            serviceName: http
            path: /                       # new, optional (default /)
            pathType: Prefix              # new, optional (default Prefix)
  webhooks:                               # a second Ingress, without the auth
    httpsRedirect: true
    rules:
      www:
        subdomain: www
        paths:
          webhook:
            path: /webhook
            podName: app
            serviceName: http
```

**Migration from 0.9.0**
1. Move `ingress` under `ingresses.<key>`, indented one level. Keep its `name` so the
   Ingress keeps its name and Helm updates it in place:

   ```yaml
   # 0.9.0                       # 0.10.0
   ingress:                      ingresses:
     name: my-app                  web:
     httpsRedirect: true             name: my-app
     rules: ...                      httpsRedirect: true
                                     rules: ...
   ```
2. If you used `middlewares` (basic auth), nothing changes in its values; Helm replaces
   the Middleware with its `traefik.io/v1alpha1` version on upgrade. That API group
   exists since Traefik 2.10.
3. If you relied on the CORS headers of `custom-response-headers`, add a `headers`
   middleware and attach it to the Ingress.

With these changes, 0.10.0 renders the same Ingresses as 0.9.0, without the Traefik 1.x
annotations (checked with the `infrastructure` and `mtg-tools` services).

Template: [`templates/values-0.10.0.yaml`](templates/values-0.10.0.yaml)

### 0.9.0

*2026-12-26. Bug-fix release.*

**Fixed**
- Container-level `securityContext` renders valid YAML again (`nindent 12`). It is
  rendered as-is, so nested values such as `capabilities` work. Broken since 0.5.8.
- `ingress.httpsRedirect: true` renders valid YAML. Broken since 0.6.1.
- Several `externalIngress` entries are separated by `---` and render as separate
  manifests. Broken since 0.4.0.
- `hostPath[].readOnly: false` is honoured. Before, `default true false` always returned
  `true`. The default stays `true`.

**Added**
- `ingress.middlewares`: a list of `middlewares` keys attached to the ingress. Each key is
  added to the `traefik.ingress.kubernetes.io/router.middlewares` annotation as
  `<namespace>-<names[key]>@kubernetescrd`, together with the HTTPS redirect when
  `httpsRedirect` is set. The annotation is only rendered when one of them is set.

**`values.yaml` changes**

```yaml
deployments:
  <d>:
    containers:
      <c>:
        securityContext:          # works again, rendered as-is
          allowPrivilegeEscalation: false
          capabilities: {drop: [ALL]}

hostPath:
  <key>:
    - name: logs
      path: /var/log/my-app
      mountPath: /logs
      readOnly: false             # now honoured (default true)

ingress:
  httpsRedirect: true             # works again; the Middleware must already exist
  middlewares:                    # new, optional: keys of `middlewares`
    - auth

externalIngress:                  # several entries now work
  nas: {subdomain: nas, destinationIp: 192.168.1.20, port: 5000}
  router: {subdomain: router, destinationIp: 192.168.1.1, port: 443}
```

**Migration from 0.8.0**: no change needed. With the values of 0.8.0, 0.9.0 renders
exactly the same manifests (checked with `templates/values-0.8.0.yaml`). Behaviour only
changes if you had set one of these:
- `hostPath[].readOnly: false`: the mount is now writable, as requested. Remove the line
  if you relied on the mount being read-only.
- `ingress.httpsRedirect: true` or container `securityContext`: these used to make
  rendering fail, so they could not have been deployed.

Template: [`templates/values-0.9.0.yaml`](templates/values-0.9.0.yaml)

### 0.8.0

*2026-12-26. Chart description: "Adding TCP ingress with TLS and deployment strategy".*

**Added**
- `tcpIngress`: creates a Traefik `IngressRouteTCP` (`traefik.io/v1alpha1`) per route,
  matched by SNI and terminated with TLS. When `alpnProtocols` is set, it also creates a
  `TLSOption` with the same name and links it to the route.
- `deployments.<d>.strategy`: rendered as-is into the Deployment `spec.strategy`.

**`values.yaml` changes**

```yaml
deployments:
  <d>:
    strategy:                 # new, optional, any Deployment strategy
      type: RollingUpdate
      rollingUpdate: {maxSurge: 1, maxUnavailable: 0}

tcpIngress:                   # new, optional
  <p>:                        # pod key, must exist in `names` and `services`
    <route>:                  # route name: <names[p]>-<route>
      entryPoint: postgres    # Traefik entrypoint
      host: db.example.com    # HostSNI match
      serviceName: <s>        # port taken from services.<p>.<s>.ports.main.port
      tlsSecret: my-tls
      alpnProtocols: [postgresql]   # optional, creates a TLSOption
```

**Migration from 0.7.0**: no change needed. The cluster needs the Traefik CRDs in the
`traefik.io` API group (Traefik v2.10+ or v3) to use `tcpIngress`.

Template: [`templates/values-0.8.0.yaml`](templates/values-0.8.0.yaml)

### 0.7.0

*2026-11-25.*

**Added**
- `deployments.<d>.hostAliases`: rendered as-is into the pod `hostAliases`.

**`values.yaml` changes**

```yaml
deployments:
  <d>:
    hostAliases:              # new, optional
      - ip: 10.0.0.10
        hostnames: [legacy.internal]
```

**Migration from 0.6.3**: no change needed.

Template: [`templates/values-0.7.0.yaml`](templates/values-0.7.0.yaml)

### 0.6.3

*2025-11-13. **Breaking release.***

**Added**
- Several Services per pod: `services` gains a level.
- Several backends per ingress rule, through `ingress.rules.<r>.paths`.
- `middlewares`: Traefik basic-auth `Middleware` (`traefik.containo.us/v1alpha1`), named
  `names[<key>]`.

**Changed**
- Service names change from `names[<p>]` to `names[<p>]-<s>`.
- The ingress backend becomes `names[podName]-<serviceName>`, and its port is
  `services.<podName>.<serviceName>.ports.main.port`.

**`values.yaml` changes**

```yaml
# Before (0.6.1)                      # After (0.6.3)
services:                             services:
  app:                                  app:
    type: ClusterIP                       http:              # new level: service key
    ports:                                  type: ClusterIP
      main: {protocol: TCP,                 ports:
             port: 80,                        main: {protocol: TCP,
             targetPort: 8080}                       port: 80,
                                                     targetPort: 8080}

ingress:                              ingress:
  name: my-app-ingress                  name: my-app-ingress
  rules:                                rules:
    web:                                  web:
      subdomain: www                        subdomain: www
      serviceName: app                      paths:             # replaces serviceName
                                              root:
                                                podName: app       # key in names/services
                                                serviceName: http  # key under services.app

                                      middlewares:             # new, optional
                                        auth:                  # must exist in `names`
                                          basicAuth:
                                            secret: my-users-secret
```

**Migration from 0.6.1**
1. Move every `services.<p>` block one level down, under a service key of your choice
   (for example `http`).
2. In each `ingress.rules.<r>`, replace `serviceName: <p>` with
   `paths: {<any key>: {podName: <p>, serviceName: <s>}}`.
3. **Service DNS names change** (`my-app` becomes `my-app-http`). Update every reference
   to them: `configmaps` values such as `DB_HOST`, other applications, `externalIngress`
   targets, and so on.
4. On upgrade, Helm deletes the old Services and creates the new ones, so expect a short
   interruption while the ingress switches to the new Service.
5. Optional: add `middlewares` (the key must also be added to `names`). They are not
   attached to the ingress automatically.

Template: [`templates/values-0.6.3.yaml`](templates/values-0.6.3.yaml)

### 0.6.1

*2025-11-13. Partial: the new option is broken.*

**Added**
- `ingress.httpsRedirect`: meant to add the
  `traefik.ingress.kubernetes.io/router.middlewares: <namespace>-redirect-to-https@kubernetescrd`
  annotation. It renders invalid YAML (fixed in [0.9.0](#090)).

**`values.yaml` changes**

```yaml
ingress:
  httpsRedirect: true         # new, optional. Do not set it: rendering fails.
```

**Migration from 0.6.0**: no change needed. Do not set `httpsRedirect`.

Template: [`templates/values-0.6.1.yaml`](templates/values-0.6.1.yaml)

### 0.6.0

*2025-03-04.*

**Added**
- Optional `name` and `nodePort` on each service port.

**`values.yaml` changes**

```yaml
services:
  <p>:
    type: NodePort
    ports:
      main:
        protocol: TCP
        port: 5432
        targetPort: 5432
        name: postgres        # new, optional
        nodePort: 30432       # new, optional (NodePort / LoadBalancer services)
```

**Migration from 0.5.10**: no change needed. Kubernetes requires a `name` on every port
of a Service that has more than one port: add one if you declare several.

Template: [`templates/values-0.6.0.yaml`](templates/values-0.6.0.yaml)

### 0.5.10

*2024-08-24.*

**Added**
- `privateRegistry`: when `true`, every pod gets `imagePullSecrets: [{name: regcred}]`.

**`values.yaml` changes**

```yaml
privateRegistry: true         # new, optional, default off
```

**Migration from 0.5.9**: no change needed. If you enable it, create the secret first:
`kubectl -n <namespace> create secret docker-registry regcred --docker-server=… --docker-username=… --docker-password=…`.

Template: [`templates/values-0.5.10.yaml`](templates/values-0.5.10.yaml)

### 0.5.9

*2024-04-28.*

**Added**
- `deployments.<d>.dnsConfig.options`, rendered as-is.

**Changed**
- `dnsConfig.nameservers` is now optional (it was required whenever `dnsConfig` was set).

**`values.yaml` changes**

```yaml
deployments:
  <d>:
    dnsConfig:
      nameservers: [1.1.1.1]  # now optional
      options:                # new, optional
        - name: ndots
          value: "2"
```

**Migration from 0.5.8**: no change needed.

Template: [`templates/values-0.5.9.yaml`](templates/values-0.5.9.yaml)

### 0.5.8

*2024-04-28.*

**Fixed**
- Pod-level `securityContext` is rendered with `toYaml`: nested values work and the output
  is valid.

**Changed (regression)**
- Container-level `securityContext` also switched to `toYaml`, with the wrong indentation:
  rendering now fails as soon as it is set
  (fixed in [0.9.0](#090)).

**`values.yaml` changes**: none in structure.

**Migration from 0.5.3**
- If you set `deployments.<d>.containers.<c>.securityContext`, **remove it**, or rendering
  fails. Move what you can to the pod-level `deployments.<d>.securityContext`
  (`runAsUser`, `runAsNonRoot`, `fsGroup`, …).
  `allowPrivilegeEscalation`, `capabilities` and `readOnlyRootFilesystem` exist only at
  container level and cannot be set again until 0.9.0.
- You can now set the pod-level `securityContext`.

Template: [`templates/values-0.5.8.yaml`](templates/values-0.5.8.yaml)

### 0.5.3

*2024-04-28. Chart description: "Adding security context in deployment". Partial.*

**Added**
- `deployments.<d>.securityContext` (pod level). Broken: it is rendered as a YAML list,
  which Kubernetes rejects.
- `deployments.<d>.containers.<c>.securityContext` (container level). Only flat
  `key: value` pairs render correctly; nested values such as `capabilities` do not.
- `mountedConfigmaps.<d>.<c>[].subPath`: mounts a single key of the ConfigMap as a file.

**Removed**
- The default `values.yaml` shipped in 0.4.3 is empty again.

**`values.yaml` changes**

```yaml
deployments:
  <d>:
    securityContext: {...}            # new. Broken in 0.5.3, do not set
    containers:
      <c>:
        securityContext:              # new, flat keys only
          allowPrivilegeEscalation: false

mountedConfigmaps:
  <d>:
    <c>:
      - name: my-config
        mountPath: /etc/app/config.yaml
        subPath: config.yaml          # new, optional
```

**Migration from 0.4.3**
- No change needed.
- If you added `externalIngress.gitlab: null` to clear the 0.4.3 defaults, you can remove
  it.

Template: [`templates/values-0.5.3.yaml`](templates/values-0.5.3.yaml)

### 0.4.3

*2023-12-09.*

**Fixed** (`externalIngress` works from this version on)
- The Endpoints object is named `<name>-service`, like its Service, so Kubernetes links them.
- `destinationIp` is quoted.
- The Traefik v1 annotations are removed from the external Ingress.

**Note**: this is the only version that ships a non-empty default `values.yaml`:

```yaml
namespace: justanotheringress
externalIngress:
  gitlab: {subdomain: gitlab, destinationIp: 192.168.1.1, port: 443}
```

Helm merges these defaults with your values. Unless you override them, you get a
`gitlab` external ingress pointing at `192.168.1.1`. Combined with one entry of your own,
the manifest breaks (fixed in [0.9.0](#090)).

**Migration from 0.4.2**: set `namespace` explicitly (you probably already do) and add:

```yaml
externalIngress:
  gitlab: null                # removes the default entry
```

Template: [`templates/values-0.4.3.yaml`](templates/values-0.4.3.yaml)

### 0.4.2

*2023-12-09. Partial.*

**Fixed**: the external Service uses `apiVersion: v1`.
**Still broken**: the Endpoints name (`<name>-endpoints`) does not match the Service.

**Migration from 0.4.1**: no change needed.

Template: [`templates/values-0.4.2.yaml`](templates/values-0.4.2.yaml)

### 0.4.1

*2023-12-09. Partial.*

**Fixed**: the external Service and Endpoints are created in `namespace`.
**Still broken**: the Service uses `apiVersion: v2`, and the Endpoints name does not match.

**Migration from 0.4.0**: no change needed.

Template: [`templates/values-0.4.1.yaml`](templates/values-0.4.1.yaml)

### 0.4.0

*2023-12-09. Partial.*

**Added**
- `externalIngress`: exposes a service that runs outside the cluster. Creates a headless
  Service, a manual Endpoints object pointing at `destinationIp`, and a TLS Ingress on
  `<subdomain>.<hostname>`. Not usable before 0.4.3.

**`values.yaml` changes**

```yaml
externalIngress:              # new, optional
  <name>:                     # resources are named <name>-service / <name>-ingress
    subdomain: nas
    destinationIp: 192.168.1.20
    port: 5000                # used for the Service, the Endpoints and the backend
```

`secrets.ssl.name` must be set (TLS).

**Migration from 0.3.11**: no change needed. Wait for 0.4.3 before using `externalIngress`.

Template: [`templates/values-0.4.0.yaml`](templates/values-0.4.0.yaml)

### 0.3.11

*2023-12-09.*

**Fixed**: the TLS block of the multi-rule ingress renders: one TLS entry per rule, with
the host `<rules.<r>.subdomain>.<hostname>`. First release in which the 0.3.8 ingress
works fully.

**Migration from 0.3.10**: no change needed. If you come from 0.3.8, you can drop the
top-level `subdomain`.

Template: [`templates/values-0.3.11.yaml`](templates/values-0.3.11.yaml)

### 0.3.10

*2023-12-09. Broken whenever `ingress` is set.*

**Fixed**: the `$Values` typo from 0.3.9.
**Still broken**: `.Values.hostname` is read inside a `range`, and rendering fails with a
nil pointer as soon as `ingress` is set.

**Migration**: go straight to 0.3.11 (same values).

Template: [`templates/values-0.3.10.yaml`](templates/values-0.3.10.yaml) (ingress commented out)

### 0.3.9

*2023-12-09. **Broken**: `parse error … undefined variable "$Values"` with any values.*

Meant to emit one TLS entry per ingress rule instead of the top-level `subdomain`.

**Migration**: skip this version and use 0.3.11 (same values).

Template: [`templates/values-0.3.9.yaml`](templates/values-0.3.9.yaml) (written for 0.3.11)

### 0.3.8

*2023-12-09. **Breaking release.***

**Changed**
- The single ingress driven by `ingressTarget` and `subdomain` is replaced by an `ingress`
  map with several rules (one host per rule).
- The Ingress is named `ingress.name` instead of `names[ingressTarget]`.

**Bug**: the TLS section still uses the top-level `subdomain`, so you must keep that key,
and every rule shares one TLS host. Fixed in 0.3.11.

**`values.yaml` changes**

```yaml
# Before (0.3.5)                      # After (0.3.8)
subdomain: www                        subdomain: www          # still needed for TLS in 0.3.8 only
ingressTarget: app                    ingress:
                                        name: my-app-ingress  # Ingress resource name
                                        rules:
                                          web:                # any key
                                            subdomain: www
                                            serviceName: app  # key in `names` and `services`
```

**Migration from 0.3.5**
1. Replace `ingressTarget: <p>` with `ingress.name` and one `ingress.rules.<r>` entry
   using `subdomain` and `serviceName: <p>`.
2. Keep the top-level `subdomain` on 0.3.8; remove it on 0.3.11+.
3. The Ingress resource is renamed, so Helm deletes the old one and creates the new one.
   Expect a short interruption.

Recommended: migrate straight to 0.3.11.

Template: [`templates/values-0.3.8.yaml`](templates/values-0.3.8.yaml)

### 0.3.5

*2023-11-27.*

**Fixed**: `readOnly` moves from the pod volume (where it is not a valid field) to the
container `volumeMounts`. First release in which `hostPath` is fully usable.

**Migration from 0.3.4**: no change needed. `readOnly` defaults to `true` and cannot be
turned off (fixed in [0.9.0](#090)).

Template: [`templates/values-0.3.5.yaml`](templates/values-0.3.5.yaml)

### 0.3.4

*2023-11-27.*

**Added**
- `deployments.<d>.containers.<c>.command`: overrides the image entrypoint.

**`values.yaml` changes**

```yaml
deployments:
  <d>:
    containers:
      <c>:
        command: [/usr/local/bin/my-app]   # new, optional
        args: [--port=8080]
```

**Migration from 0.3.3**: no change needed.

Template: [`templates/values-0.3.4.yaml`](templates/values-0.3.4.yaml)

### 0.3.3

*2023-11-27. **Breaking** for `hostPath`.*

**Changed**
- `hostPath` uses the same shape as `persistentVolumes`: one flat list per key. Container
  mounts read `hostPath.<c>` and pod volumes read `hostPath.<d>`.

**Bug**: `readOnly` is still rendered inside the pod `volumes[].hostPath` block, where it
is not a valid field. Fixed in 0.3.5.

**`values.yaml` changes**

```yaml
# Before (0.3.0 to 0.3.2, never worked)   # After (0.3.3+)
hostPath:                                  hostPath:
  <d>:                                       <key>:          # deployment key == container key
    <c>:                                       - name: host-logs
      - name: host-logs                          path: /var/log/my-app
        path: /var/log/my-app                    type: DirectoryOrCreate   # default Directory
        mountPath: /logs                         mountPath: /logs
```

**Migration from 0.3.2**: `hostPath` never worked before, so remove the container level if
you had added it. Prefer 0.3.5 before using `hostPath`.

Template: [`templates/values-0.3.3.yaml`](templates/values-0.3.3.yaml)

### 0.3.2

*2023-11-27. OK, but `hostPath` is unusable.*

**Fixed**: the 0.3.1 parse error.
**Still broken**: container mounts read `hostPath.<d>.<c>` while pod volumes read
`hostPath.<d>` as a flat list. No value satisfies both.

**Migration from 0.3.1**: no change needed. Do not use `hostPath`.

Template: [`templates/values-0.3.2.yaml`](templates/values-0.3.2.yaml)

### 0.3.1

*2023-11-27. **Broken**: `parse error … undefined variable "$hostPathExists"` with any values.*

Partial refactor of `hostPath`. **Migration**: skip it, use 0.3.2.

Template: [`templates/values-0.3.1.yaml`](templates/values-0.3.1.yaml) (written for 0.3.2)

### 0.3.0

*2023-11-27.*

**Added**
- `deployments.<d>.dnsPolicy` and `deployments.<d>.dnsConfig.nameservers`.
- `hostPath`. Unusable in this version: the pod `volumes` block is only rendered when a
  PVC or a mounted ConfigMap exists, and container mounts and pod volumes expect
  incompatible shapes.

**`values.yaml` changes**

```yaml
deployments:
  <d>:
    dnsPolicy: ClusterFirst   # new, optional
    dnsConfig:                # new, optional
      nameservers:            # required when dnsConfig is set (until 0.5.9)
        - 1.1.1.1

hostPath: {...}               # new, do not use before 0.3.5
```

**Migration from 0.2.22**: no change needed.

Template: [`templates/values-0.3.0.yaml`](templates/values-0.3.0.yaml)

### 0.2.22

*2023-11-27. Oldest published version: the baseline.*

Features: Deployments with several containers and `args`; ConfigMaps (created and injected
with `envFrom`); env vars from existing Secrets; ConfigMaps mounted as files; hostPath
PersistentVolumes with PVCs; one Service per pod; a single Traefik Ingress with TLS.

Template: [`templates/values-0.2.22.yaml`](templates/values-0.2.22.yaml)

## Appendix: 0.2.22 baseline `values.yaml`

Every later structure change is described relative to this one.

```yaml
namespace: my-app               # namespace of every resource
hostname: example.com           # base domain
subdomain: www                  # ingress host: <subdomain>.<hostname>
ingressTarget: app              # key in `names` and `services`: Ingress name and backend

names:                          # logical key -> Kubernetes name (deployments, containers, services)
  app: my-app
images:                         # container key -> image
  app: ghcr.io/acme/my-app:1.0.0

deployments:
  <d>:
    containers:
      <c>:                      # or {} when it needs no options
        args: [--port=8080]

configmaps:                     # keyed by container key: created if `data` is set,
  <c>:                          # always injected with envFrom
    - name: my-app-env
      data: {LOG_LEVEL: info}

secrets:
  ssl:
    name: example-com-tls       # TLS secret of the ingress
  <c>:                          # env vars read from existing Secrets
    - varName: DB_PASSWORD
      valueFrom: {name: db-credentials, key: password}

persistentVolumes:              # deployment key == container key
  <key>:
    - name: data
      claimName: data
      storage: 5Gi
      storageClassName: manual
      hostPath: /srv/data
      mountPath: /data

mountedConfigmaps:
  <d>:
    <c>:
      - name: my-app-config     # an existing ConfigMap
        mountPath: /etc/my-app

services:
  <p>:                          # Service named names[<p>], selects app=names[<p>]
    type: ClusterIP
    ports:
      main: {protocol: TCP, port: 80, targetPort: 8080}   # `main` is used by the ingress
```
