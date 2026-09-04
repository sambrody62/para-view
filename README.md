# para-view

Static viewer for [para-assistant](https://github.com/sambrody62/para-assistant) share pages.

Supabase serves edge-function responses on `*.supabase.co` as `text/plain` (anti-phishing),
so HTML can't render there. This GitHub Pages site is the rendering shell: it reads the
`?t=<token>` from the URL, fetches the page content as JSON from the `view` edge function,
and injects the server-rendered (entity-escaped) fragment.

No content lives here — the token in the link is the only secret, and pages expire
server-side after 7 days.
