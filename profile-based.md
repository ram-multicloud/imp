# Helm profiles with `--set` (parent chart and subcharts)

Ship only the `.tgz` and pick a profile with one flag:

```bash
helm install myapp mychart-0.1.0.tgz --set global.profile.name=small
```

No script or extra files are needed. It works with the Helm CLI and Argo CD.

> **Not yet tested** with Helm or Argo CD. Run the checks in step 6 first.

## How it works

- All profiles live in the parent `values.yaml`, under `global`.
- Helm passes `global` to every subchart.
- A helper template merges the selected profile over each chart's defaults.

## 1. Layout

```
mychart/
├── Chart.yaml
├── values.yaml              # parent defaults and all profiles
├── templates/
│   ├── _helpers.tpl
│   └── deployment.yaml
└── charts/
    ├── api/
    │   ├── Chart.yaml
    │   ├── values.yaml
    │   └── templates/deployment.yaml
    └── worker/              # same structure as api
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
replicaCount: 1
image: nginx:1.27

global:
  profile:
    name: small              # default profile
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

Each key under a profile must match the chart name, or its alias.

`values.yaml` in `api` and `worker`:

```yaml
replicaCount: 1
image: nginx:1.27
resources: {}
```

## 4. Helper

`mychart/templates/_helpers.tpl` (subcharts use it too):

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

Use this `templates/deployment.yaml` in the parent and in both subcharts:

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

## 6. Package and check

```bash
helm lint ./mychart
helm package ./mychart      # creates mychart-0.1.0.tgz

# Expect replicas 1, 1, 1
helm template myapp mychart-0.1.0.tgz | grep -E 'name:|replicas:'

# Expect parent 3, api 4, worker 6
helm template myapp mychart-0.1.0.tgz --set global.profile.name=large | grep -E 'name:|replicas:'

# Expect the error "unknown profile: huge"
helm template myapp mychart-0.1.0.tgz --set global.profile.name=huge
```

## 7. Deploy with the Helm CLI

```bash
helm install myapp mychart-0.1.0.tgz \
  --set global.profile.name=large \
  -n myns --create-namespace

helm upgrade myapp mychart-0.1.0.tgz \
  --set global.profile.name=large -n myns
```

Pass the profile on every upgrade, so the release does not change size by accident.

## 8. Deploy with Argo CD

Push the chart to a registry that Argo CD has configured as a Helm repository (with `enableOCI: "true"`):

```bash
helm push mychart-0.1.0.tgz oci://registry.example.com/charts
```

`applicationset.yaml`:

```yaml
apiVersion: argoproj.io/v1alpha1
kind: ApplicationSet
metadata:
  name: myapp
  namespace: argocd
spec:
  goTemplate: true
  generators:
    - list:
        elements:
          - {env: dev, profile: small}
          - {env: prod, profile: large}
  template:
    metadata:
      name: 'myapp-{{.env}}'
    spec:
      project: default
      source:
        repoURL: registry.example.com/charts   # no oci:// prefix
        chart: mychart
        targetRevision: 0.1.0
        helm:
          releaseName: myapp
          parameters:
            - name: global.profile.name
              value: '{{.profile}}'
      destination:
        server: https://kubernetes.default.svc
        namespace: 'myapp-{{.env}}'
      syncPolicy:
        syncOptions:
          - CreateNamespace=true
```

Manage each release with either the Helm CLI or Argo CD, not both.

## Limitations

| Behaviour | What to do |
|---|---|
| The profile wins over `--set replicaCount=...` | Set the profile key: `--set global.profiles.large.api.replicaCount=8` |
| `false` or `0` in a profile may not override a non-empty default | Keep that default empty |
| Third-party subcharts read `.Values` and ignore the profile | Override them with `-f`, under the subchart name |
| Subcharts depend on the parent's helper | Lint and deploy them through the parent |
