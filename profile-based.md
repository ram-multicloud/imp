# Helm profile-based deployment (parent chart and subcharts)

Deploy one packaged chart (`.tgz`) and pick the sizing with a single flag:

```bash
helm upgrade --install myapp mychart-0.1.0.tgz --set global.profile.name=small
```

> **Not yet tested:** these templates have not been rendered with Helm. Run the checks in step 7 before using them on a cluster.

## How it works

- All profiles live in the parent `values.yaml`, under `global`.
- Helm passes `global` to every subchart.
- A helper template merges the selected profile over each chart's own defaults.

## 1. Layout

```
mychart/
├── Chart.yaml
├── values.yaml
├── templates/
│   ├── _helpers.tpl
│   └── deployment.yaml
└── charts/
    ├── api/
    │   ├── Chart.yaml
    │   ├── values.yaml
    │   └── templates/deployment.yaml
    └── worker/
        ├── Chart.yaml
        ├── values.yaml
        └── templates/deployment.yaml
```

## 2. Chart.yaml files

`mychart/Chart.yaml`:

```yaml
apiVersion: v2
name: mychart
version: 0.1.0
```

`mychart/charts/api/Chart.yaml` (for `worker`, change the name):

```yaml
apiVersion: v2
name: api
version: 0.1.0
```

## 3. Values

`mychart/values.yaml`:

```yaml
# Parent defaults
replicaCount: 1
image: nginx:1.27

global:
  profile:
    name: small          # default profile
  profiles:
    small:
      mychart:
        replicaCount: 1
      api:
        replicaCount: 1
        resources:
          requests: {cpu: 100m, memory: 128Mi}
      worker:
        replicaCount: 1
    large:
      mychart:
        replicaCount: 3
      api:
        replicaCount: 4
        resources:
          requests: {cpu: 500m, memory: 512Mi}
      worker:
        replicaCount: 6
```

Each key under a profile must match the chart name, or its alias if you set one.

`mychart/charts/api/values.yaml` and `mychart/charts/worker/values.yaml`:

```yaml
replicaCount: 1
image: nginx:1.27
resources: {}
```

## 4. Helper

`mychart/templates/_helpers.tpl`. Subcharts can use it too, because template names are shared across the whole release.

```yaml
{{- define "profile.values" -}}
{{- $name := .Values.global.profile.name -}}
{{- if not (hasKey .Values.global.profiles $name) -}}
  {{- fail (printf "unknown profile: %s" $name) -}}
{{- end -}}
{{- $override := dig $name .Chart.Name (dict) .Values.global.profiles -}}
{{- $base := .Values | toYaml | fromYaml -}}
{{- mergeOverwrite $base $override | toYaml -}}
{{- end -}}
```

## 5. Templates

Use the same `deployment.yaml` in the parent and in both subcharts:

```yaml
{{- $v := include "profile.values" . | fromYaml }}
apiVersion: apps/v1
kind: Deployment
metadata:
  name: {{ .Release.Name }}-{{ .Chart.Name }}
spec:
  replicas: {{ $v.replicaCount }}
  selector:
    matchLabels:
      app: {{ .Release.Name }}-{{ .Chart.Name }}
  template:
    metadata:
      labels:
        app: {{ .Release.Name }}-{{ .Chart.Name }}
    spec:
      containers:
        - name: {{ .Chart.Name }}
          image: {{ $v.image }}
          {{- with $v.resources }}
          resources:
            {{- toYaml . | nindent 12 }}
          {{- end }}
```

Read values from `$v`, not `.Values`, or the profile is ignored.

## 6. Package

```bash
helm lint ./mychart
helm package ./mychart      # creates mychart-0.1.0.tgz
```

## 7. Check before deploying

```bash
# Expect replicas 1, 1, 1
helm template myapp mychart-0.1.0.tgz | grep -E 'name:|replicas:'

# Expect parent 3, api 4, worker 6
helm template myapp mychart-0.1.0.tgz --set global.profile.name=large | grep -E 'name:|replicas:'

# Expect the error "unknown profile: huge"
helm template myapp mychart-0.1.0.tgz --set global.profile.name=huge
```

## 8. Deploy

```bash
helm upgrade --install myapp mychart-0.1.0.tgz \
  --namespace myns --create-namespace \
  --set global.profile.name=large

helm get values myapp -n myns      # shows the profile you passed
```

Pass the profile on every upgrade, so the release does not change size by accident.

## Add a profile or environment

Add a block under `global.profiles` (for example `prod:`), then package again. To add it without repackaging, put it in a separate file:

```yaml
# prod.yaml
global:
  profile:
    name: prod
  profiles:
    prod:
      api:
        replicaCount: 5
```

```bash
helm upgrade --install myapp mychart-0.1.0.tgz -f prod.yaml
```

## Limitations

| Behaviour | What to do |
|---|---|
| The profile wins over `--set replicaCount=...` | Override the profile key: `--set global.profiles.large.api.replicaCount=8` |
| `false` or `0` in a profile may not override a non-empty default | Keep the default empty, or set that value with `-f` on the normal key |
| Third-party subcharts read `.Values`, so they ignore the profile | Override them with `-f`, under the subchart name |
| Subcharts depend on the parent's helper | Lint and deploy them through the parent |
