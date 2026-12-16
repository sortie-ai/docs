{{- $doc := .doc -}}
{{- $s := .schema -}}
{{- $path := .path -}}
{{- range seq 8 -}}
  {{- with index $s "$ref" -}}
    {{- $s = index $doc.components.schemas (strings.TrimPrefix "#/components/schemas/" .) -}}
  {{- end -}}
{{- end -}}
{{- range $s.anyOf -}}
  {{- partial "http-api/fields.md" (dict "doc" $doc "schema" . "path" $path) -}}
{{- end -}}
{{- range $s.oneOf -}}
  {{- partial "http-api/fields.md" (dict "doc" $doc "schema" . "path" $path) -}}
{{- end -}}
{{- with $s.items -}}
  {{- partial "http-api/fields.md" (dict "doc" $doc "schema" . "path" (print $path "[]")) -}}
{{- end -}}
{{- if reflect.IsMap $s.additionalProperties -}}
  {{- partial "http-api/fields.md" (dict "doc" $doc "schema" $s.additionalProperties "path" (print $path "{}")) -}}
{{- end -}}
{{- range $name, $member := $s.properties -}}
  {{- $memberPath := cond (eq $path "") $name (print $path "." $name) -}}
  {{- printf "| `%s`%s | %s | %s |\n" $memberPath (cond $member.deprecated " (deprecated)" "") (partial "http-api/type.md" (dict "doc" $doc "schema" $member)) (cond (in $s.required $name) "yes" "no") -}}
  {{- partial "http-api/fields.md" (dict "doc" $doc "schema" $member "path" $memberPath) -}}
{{- end -}}
