# AnonymousOverflow

AnonymousOverflow lets you browse StackOverflow (and other Stack Exchange sites) without the cluttered interface, ads and trackers: pages are fetched server-side and re-rendered as minimal, JavaScript-free HTML, so your browser never talks to StackOverflow directly.

![Home](doc/screenshots/home.png)
![Question](doc/screenshots/question.png)

## Features

- No JavaScript, no trackers, no fingerprinting on your side
- Syntax highlighting and KaTeX math rendering, all served locally
- Image proxy so your browser does not fetch assets from StackOverflow hosts
- Supports all Stack Exchange subdomains (`/exchange/<site>/...`)
- Light and dark themes based on your browser preference

## Limitations

- The upstream app hardcodes root-relative links: it must be installed at the **root of a domain or subdomain** (use a dedicated vhost, e.g. a subdomain with a Let's Encrypt certificate).
- The instance browses StackOverflow **on your server's behalf**: your YunoHost server's IP becomes the client seen by StackOverflow. Keep the app private (the default) unless you intend to run a public instance.

## Links

- Upstream: https://github.com/httpjamesm/AnonymousOverflow
- Instance hub: https://aohub.httpjames.space
