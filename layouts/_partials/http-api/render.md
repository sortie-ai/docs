{{- $page := .page -}}
{{- $route := .route | default "" -}}
{{- $part := .part | default "" -}}
{{- $doc := partialCached "http-api/description.html" nil site.Params.apiDescriptionURL -}}
{{- $methods := slice "delete" "get" "head" "options" "patch" "post" "put" "query" "trace" -}}
{{- $fieldHeader := "\n| Field | Type | Always present |\n|---|---|---|\n" -}}
{{- $bodyHeader := "\n| Field | Type | Required |\n|---|---|---|\n" -}}
{{- if and $route (not $part) -}}
  {{- $method := index (split $route " ") 0 -}}
  {{- $path := strings.TrimPrefix (print $method " ") $route -}}
  {{- $op := false -}}
  {{- with index $doc.paths $path -}}
    {{- with index . (lower $method) -}}
      {{- $op = . -}}
    {{- end -}}
  {{- end -}}
  {{- if not $op -}}
    {{- /* A missing description has already failed the build with its own error. */ -}}
    {{- if $doc.paths -}}
      {{- errorf "The page %s calls the http-api shortcode for the route %q, which the API description does not list." $page.File.Path $route -}}
    {{- end -}}
  {{- else -}}
    {{- printf "\n### Schema of `%s`\n" $route -}}
    {{- if $op.deprecated -}}
      {{- print "\nThis route is deprecated.\n" -}}
    {{- end -}}
    {{- if index $op "x-stability-level" -}}
      {{- print "\nThis route is not yet stable and may change in any release.\n" -}}
    {{- end -}}
    {{- if $op.parameters -}}
      {{- print "\n**Parameters**\n\n| Parameter | In | Type | Required |\n|---|---|---|---|\n" -}}
      {{- range $op.parameters -}}
        {{- printf "| `%s`%s | %s | %s | %s |\n" .name (cond .deprecated " (deprecated)" "") .in (partial "http-api/type.md" (dict "doc" $doc "schema" .schema)) (cond .required "yes" "no") -}}
      {{- end -}}
    {{- end -}}
    {{- range $type, $media := $op.requestBody.content -}}
      {{- printf "\n**Request body (`%s`)**\n" $type -}}
      {{- print $bodyHeader -}}
      {{- partial "http-api/fields.md" (dict "doc" $doc "schema" $media.schema "path" "") -}}
    {{- end -}}

    {{- $order := slice -}}
    {{- $groups := newScratch -}}
    {{- range $status, $response := $op.responses -}}
      {{- $key := jsonify $response.content -}}
      {{- if not (in $order $key) -}}
        {{- $order = $order | append $key -}}
      {{- end -}}
      {{- $groups.Add $key (slice $status) -}}
    {{- end -}}
    {{- range $key := $order -}}
      {{- $statuses := $groups.Get $key -}}
      {{- $content := (index $op.responses (index $statuses 0)).content -}}
      {{- $names := slice -}}
      {{- range $statuses -}}
        {{- /* The sentences after the first repeat what the page says once for every route. */ -}}
        {{- $names = $names | append (printf "`%s` %s" . (index (split (index $op.responses .).description ". ") 0)) -}}
      {{- end -}}
      {{- $label := delimit $names ", " -}}
      {{- if $content -}}
        {{- $types := slice -}}
        {{- range $type, $media := $content -}}
          {{- $types = $types | append (printf "`%s`" $type) -}}
        {{- end -}}
        {{- $label = printf "%s (%s)" $label (delimit $types ", ") -}}
      {{- end -}}
      {{- printf "\n**%s**\n" $label -}}
      {{- range $type, $media := $content -}}
        {{- with $media.schema -}}
          {{- print $fieldHeader -}}
          {{- partial "http-api/fields.md" (dict "doc" $doc "schema" . "path" "") -}}
        {{- end -}}
        {{- with $media.itemSchema -}}
          {{- $frame := . -}}
          {{- print $fieldHeader -}}
          {{- range $name, $member := $frame.properties -}}
            {{- printf "| `%s`%s | %s | %s |\n" $name (cond $member.deprecated " (deprecated)" "") (partial "http-api/type.md" (dict "doc" $doc "schema" $member)) (cond (in $frame.required $name) "yes" "no") -}}
          {{- end -}}
          {{- range $frame.oneOf -}}
            {{- printf "\n**Event `%s`, members of the JSON in `data`**\n" .properties.event.const -}}
            {{- $payload := partial "http-api/fields.md" (dict "doc" $doc "schema" .properties.data.contentSchema "path" "") -}}
            {{- if $payload -}}
              {{- print $fieldHeader $payload -}}
            {{- else -}}
              {{- print "\nNo members are declared.\n" -}}
            {{- end -}}
          {{- end -}}
        {{- end -}}
      {{- end -}}
    {{- end -}}
  {{- end -}}
{{- else if and (eq $part "summary") (not $route) -}}
  {{- print "\n| Method | Path | Description | Content-Type |\n|---|---|---|---|\n" -}}
  {{- range $path, $item := $doc.paths -}}
    {{- range $method := $methods -}}
      {{- with index $item $method -}}
        {{- $op := . -}}
        {{- $types := slice -}}
        {{- $ok := "" -}}
        {{- range $status, $response := $op.responses -}}
          {{- if and (not $ok) (strings.HasPrefix $status "2") -}}
            {{- $ok = $status -}}
            {{- range $type, $media := $response.content -}}
              {{- $types = $types | append (printf "`%s`" $type) -}}
            {{- end -}}
          {{- end -}}
        {{- end -}}
        {{- printf "| %s | `%s` | %s | %s |\n" (upper $method) $path $op.summary (or (delimit $types ", ") "none") -}}
      {{- end -}}
    {{- end -}}
  {{- end -}}
{{- else if and (eq $part "other-routes") (not $route) -}}
  {{- $named := slice -}}
  {{- range findRESubmatch `\{\{%\s*http-api\s[^%]*?route="([^"]+)"` $page.RawContent -}}
    {{- $named = $named | append (index . 1) -}}
  {{- end -}}
  {{- range $path, $item := $doc.paths -}}
    {{- range $method := $methods -}}
      {{- with index $item $method -}}
        {{- $other := printf "%s %s" (upper $method) $path -}}
        {{- if not (in $named $other) -}}
          {{- printf "\n## %s\n\n%s\n" $other (.description | default (print .summary ".")) -}}
          {{- partial "http-api/render.md" (dict "page" $page "route" $other "part" "") -}}
        {{- end -}}
      {{- end -}}
    {{- end -}}
  {{- end -}}
{{- else -}}
  {{- errorf "The page %s calls the http-api shortcode with neither or both of route and part, or with an unknown part. Use route=\"METHOD /path\", part=\"summary\", or part=\"other-routes\"." $page.File.Path -}}
{{- end -}}
