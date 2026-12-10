# Admin tips

## Root path only

AnonymousOverflow hardcodes root-relative links, so it must be installed at the root (`/`) of a domain or subdomain. The install script refuses any other path. A dedicated subdomain (for example `overflow.example.com`) is the usual setup.

## Private vs public instance

The instance fetches StackOverflow pages from **your server's IP** and rewrites them. An open-to-visitors instance is effectively a proxy that anyone can use: abuse (scraping, load) will get your server's IP throttled or blocked by StackOverflow. The app is installed private (all users) by default; switch its main permission in the admin panel only if you intend to run a public instance.

## Rate limiting

Upstream has its own per-client-IP rate limiter, based on the `X-Forwarded-For` header set by the nginx config of this package. Do not remove that header, otherwise a single client may appear as the whole instance and get blocked globally.

## 500 errors on question pages

StackOverflow actively blocks scraping from some IPs (datacenter ranges in particular). When that happens, question pages fail (an "Error: Received a non-OK status code 403" banner or a 500) while the home page keeps working; this is an upstream behavior this package cannot fix.

## Footer says an older version

Upstream hardcodes the version string in `config/version.go` and has shipped releases without bumping it (v1.14.1 still displays "Version 1.13.0"). The packaged source is what the manifest pins; the footer text is cosmetic.
