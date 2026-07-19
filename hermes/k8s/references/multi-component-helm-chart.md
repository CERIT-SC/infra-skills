# Multi-component Helm chart with crosslinked secrets — worked example

## Context

The Matrix stack at `/home/karel/matrix/` had 14 flat YAML manifests across
`k8s/` (Synapse, CNPG, Element Web) and `agents/provisioner.yaml` (Hermes
provisioner). Four components share secrets:

- **Synapse** — the homeserver. Its `homeserver.yaml` (inside a Secret) embeds
  the DB password, OIDC client secret, appservice tokens, and the SSO client
  whitelist (which references the provisioner's hostname).
- **CNPG Postgres** — the `synapse-db-auth` basic-auth Secret carries the same
  DB password Synapse uses in its DSN.
- **Element Web** — its `config.json` (ConfigMap) references the Synapse hostname
  as `base_url` and `server_name`.
- **Provisioner** — its Secret carries the same OIDC client secret and AS token
  as Synapse; its ConfigMap references the Synapse hostname as `HS_URL` and
  `SERVER_NAME`.

Consolidating into one Helm chart means each shared value is defined once in
`values.yaml` and propagated to all consumers via `_helpers.tpl`. Changing the
Synapse hostname or any secret updates every component on `helm upgrade`.

## Chart structure (24 files → 25 rendered resources)

```
chart/
├── Chart.yaml
├── values.yaml
├── templates/
│   ├── _helpers.tpl                         # 7 helpers for hostname/secret derivation
│   ├── NOTES.txt                            # post-install summary with crosslink map
│   ├── database/
│   │   ├── db-auth-secret.yaml              # CNPG basic-auth (DB password)
│   │   ├── cnpg-cluster.yaml                # Postgres CRD
│   │   └── netpol.yaml
│   ├── synapse/
│   │   ├── config-secret.yaml               # homeserver.yaml + log.config + hermes.yaml
│   │   ├── signingkey-secret.yaml
│   │   ├── deployment.yaml                  # + PVC
│   │   ├── service.yaml                     # 2 services (http + metrics)
│   │   ├── ingress.yaml                     # 2 HTTPRoutes (redirect + route)
│   │   └── netpol.yaml
│   ├── element-web/
│   │   ├── configmap.yaml                   # config.json → Synapse
│   │   ├── deployment.yaml
│   │   ├── service.yaml
│   │   ├── ingress.yaml                     # 2 HTTPRoutes
│   │   └── netpol.yaml
│   └── provisioner/
│       ├── configmap.yaml                   # HS_URL, SERVER_NAME, OIDC config
│       ├── secret.yaml                      # OIDC secret, AS token, session secret
│       ├── deployment.yaml
│       ├── service.yaml
│       ├── ingress.yaml                     # 2 HTTPRoutes
│       └── netpol.yaml
```

## Crosslink map

| Secret value             | values.yaml path                        | Consumed by                                              |
|--------------------------|-----------------------------------------|----------------------------------------------------------|
| DB password              | `synapse.db.password`                   | CNPG db-auth Secret **+** Synapse homeserver.yaml DSN    |
| OIDC client secret       | `synapse.oidc.clientSecret`             | Synapse homeserver.yaml **+** provisioner Secret         |
| Appservice AS token      | `synapse.appservice.asToken`            | Synapse hermes.yaml **+** provisioner Secret             |
| Appservice HS token      | `synapse.appservice.hsToken`            | Synapse hermes.yaml (AS verification)                    |
| Synapse hostname         | `synapse.host` (→ `_helpers.tpl`)       | Synapse ingress, element-web config.json, provisioner HS_URL/SERVER_NAME, appservice namespace regex, signing key filename |
| Provisioner hostname     | `provisioner.host` (→ `_helpers.tpl`)   | Provisioner ingress **+** Synapse SSO client_whitelist   |

## `_helpers.tpl` key helpers

The helpers derive hostnames, URLs, and filenames from the short `host` values
using the `<host>-<namespace>.dyn.cloud.e-infra.cz` convention:

```gotemplate
{{- define "matrix.synapseHost" -}}
{{- if contains "." .Values.synapse.host -}}
{{- .Values.synapse.host -}}
{{- else -}}
{{- printf "%s-%s.dyn.cloud.e-infra.cz" .Values.synapse.host .Release.Namespace -}}
{{- end -}}
{{- end -}}

{{- define "matrix.synapseBaseUrl" -}}
{{- printf "https://%s" (include "matrix.synapseHost" .) -}}
{{- end -}}

{{- define "matrix.appserviceNamespaceRegex" -}}
{{- printf "@hermes-.*:%s" (include "matrix.synapseHost" .) -}}
{{- end -}}

{{- define "matrix.signingKeyFile" -}}
{{- printf "%s.signing.key" (include "matrix.synapseHost" .) -}}
{{- end -}}
```

## Validation

```sh
helm lint ./chart                           # passes
helm template matrix-stack ./chart --namespace personal-cerituser-ns > /dev/null  # renders 25 resources

# Crosslink verification:
OUTPUT=$(helm template matrix-stack ./chart --namespace personal-cerituser-ns)
echo "DB password: $(echo "$OUTPUT" | grep -c 'u1eo1I')"      # expect 2
echo "OIDC secret: $(echo "$OUTPUT" | grep -c 'OYrdfszl')"    # expect 2
echo "AS token:    $(echo "$OUTPUT" | grep -c 'eaxx0uQ')"     # expect 2
echo "Hostname:    $(echo "$OUTPUT" | grep -c 'synapse-')"     # expect 16
```

## Deployment order

CNPG takes 30-60s to become Ready. Apply in order:

```sh
helm install matrix-stack ./chart --namespace personal-cerituser-ns
kubectl wait cluster.postgresql.cnpg.io/synapse-db --for=condition=Ready --timeout=180s
kubectl rollout status deploy/synapse --timeout=120s
kubectl rollout status deploy/element-web --timeout=120s
kubectl rollout status deploy/hermes-provisioner --timeout=120s
```
