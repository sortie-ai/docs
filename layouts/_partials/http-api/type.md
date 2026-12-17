{{- $doc := .doc -}}
{{- $s := .schema -}}
{{- range seq 8 -}}
  {{- with index $s "$ref" -}}
    {{- $s = index $doc.components.schemas (strings.TrimPrefix "#/components/schemas/" .) -}}
  {{- end -}}
{{- end -}}
{{- if or $s.anyOf $s.oneOf -}}
  {{- $alternatives := slice -}}
  {{- range $s.anyOf -}}
    {{- $alternatives = $alternatives | append (partial "http-api/type.md" (dict "doc" $doc "schema" .)) -}}
  {{- end -}}
  {{- range $s.oneOf -}}
    {{- $alternatives = $alternatives | append (partial "http-api/type.md" (dict "doc" $doc "schema" .)) -}}
  {{- end -}}
  {{- delimit $alternatives " or " -}}
{{- else -}}
  {{- $values := $s.additionalProperties -}}
  {{- if reflect.IsMap $values -}}
    map of {{ partial "http-api/type.md" (dict "doc" $doc "schema" $values) }}
  {{- else if eq (string $s.type) "array" -}}
    array of {{ partial "http-api/type.md" (dict "doc" $doc "schema" $s.items) }}
  {{- else if $s.type -}}
    {{ $s.type }}
  {{- else if $s.properties -}}
    object
  {{- else -}}
    any
  {{- end -}}
  {{- with $s.format }} ({{ . }}){{ end -}}
  {{- with $s.enum -}}
    {{- $codes := slice -}}
    {{- range . }}{{ $codes = $codes | append (printf "`%v`" .) }}{{ end -}}
    , one of {{ delimit $codes ", " }}
  {{- end -}}
  {{- if and (isset $s "minimum") (isset $s "maximum") -}}
    , from {{ $s.minimum }} to {{ $s.maximum }}
  {{- else if isset $s "minimum" -}}
    , at least {{ $s.minimum }}
  {{- else if isset $s "maximum" -}}
    , at most {{ $s.maximum }}
  {{- end -}}
  {{- if isset $s "maxItems" }}, at most {{ $s.maxItems }} items{{ end -}}
{{- end -}}
