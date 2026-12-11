# curlplus

A curl wrapper CLI, run as `npx curlplus ...`.

- By default, resolves hostnames with public DNS (e.g. 1.1.1.1 / 8.8.8.8) instead of the system resolver.
- So a Tailscale Funnel URL (e.g. `https://<name>.<tailnet>.ts.net`) reaches its public endpoint even from inside the same tailnet or k8s cluster, not an internal 100.x address.
- Status: planning. Not implemented yet.
