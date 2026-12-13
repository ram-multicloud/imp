# Claude CLI prompt: add profile support to my Helm charts

## How to use

1. Copy this file and `helm-profile-deployment.md` into the root of your chart repository.
2. Commit your current work, so you can review or undo the changes.
3. Run `claude` in that folder.
4. Enter: `Read claude-cli-prompt.md and follow the Prompt section.`

## Prompt

Add profile support to the Helm main (parent) chart and its subcharts in this repository. `helm-profile-deployment.md` is a reference example. Where it differs from this prompt, follow this prompt.

**Goal**

`helm install <release> <chart>.tgz --set global.profile.name=small` must apply the `small` overrides to the main chart and every subchart. It must also work in Argo CD through `helm.parameters`. No wrapper script and no external values files.

**Step 1: inspect, then show me a plan and wait for my approval**

- Find the main chart and all subcharts, including `dependencies` in `Chart.yaml`.
- Say which subcharts are local source we can edit, and which are third-party or packaged. Do not edit third-party charts. List how to override them instead.
- List every template and value that a profile needs to control, such as replicas, resources, autoscaling, environment variables and storage.
- Propose `small` and `large` values based on the current ones. Mark every value you made up.

**Step 2: implement**

- Put all profiles in the main chart's `values.yaml` under `global.profiles.<profile>.<chart name or alias>`.
- Set `global.profile.name: ""` as the default. An empty name must render exactly what the chart renders today.
- Add this helper to the main chart's `templates/_helpers.tpl`:

```yaml
{{- define "profile.values" -}}
{{- $vals := .Values | toYaml | fromYaml -}}
{{- $global := .Values.global | default dict -}}
{{- $name := dig "profile" "name" "" $global -}}
{{- if $name -}}
  {{- $profiles := $global.profiles | default dict -}}
  {{- if not (hasKey $profiles $name) -}}
    {{- fail (printf "unknown profile: %s" $name) -}}
  {{- end -}}
  {{- $override := dig $name .Chart.Name (dict) $profiles -}}
  {{- $vals = mergeOverwrite $vals ($override | default dict) -}}
{{- end -}}
{{- toYaml $vals -}}
{{- end -}}
```

- In each template that uses profiled values, load `{{- $v := include "profile.values" $ | fromYaml }}` and read from `$v` instead of `.Values`. Check `with`, `range` and named helpers, where the context changes.
- Keep resource names, labels and selectors unchanged.
- Check integers after the YAML round trip. Add `| int` where a large number could render in scientific notation.
- Bump the chart versions. Update `dependencies` and `Chart.lock` if needed.

**Step 3: verify**

- Before editing, save the `helm template` output as a baseline, outside the chart folder.
- Run `helm lint` and `helm package`.
- Render the `.tgz` with no profile and compare it with the baseline. Only version labels may differ.
- Render with `small`, with `large` and with an unknown name. Show a table of the main chart and each subchart's replicas and resources per profile. The unknown name must fail.
- Check that `false` and `0` in a profile really override non-empty defaults. Report any that do not.

**Rules**

- Do not run `helm install` or `helm upgrade` against a cluster, push charts, or apply Argo CD manifests. Give me the commands instead.
- If Helm is not available, say so. Do not report anything as tested that you did not run.
- Finish with a summary of changed files, the deploy commands and an Argo CD `ApplicationSet` for this chart.
