AnonymousOverflow is a lightweight, privacy-friendly frontend for StackOverflow and other Stack Exchange sites.

Instead of your browser contacting StackOverflow (which collects IP addresses, browser fingerprints and browsing data, and serves ads and trackers), the AnonymousOverflow server fetches the question pages, strips the clutter, and serves back minimal static HTML with syntax highlighting and math rendering handled by locally served assets.

Pages are usable without JavaScript on the client side, and images are proxied through the server so that no request goes to StackOverflow image hosts from your browser.

Any Stack Exchange site can be browsed by prefixing the path with `/exchange/<site>` (for example `/exchange/serverfault/questions/12345/some-title`).
