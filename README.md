# egress-rotator site

Public landing page for **egress-rotator** — a self-hosted SOCKS5 egress
rotation engine written in Rust.

This repository contains only the static website. The product source code is
kept private.

## Deploy

GitHub Pages: publish from the `main` branch, root directory.

## Product

Self-hosted SOCKS5 egress gateway: one listener in front of the egress paths you
already run (upstream SOCKS5 chains, extra local addresses, an IPv6 `/64`), with
selection policy, per-user ACL, byte quotas, health-checked failover, UDP relay,
and Prometheus metrics.

- One-time license: **$25 per node**
- Self-hosted binary, offline Ed25519 license keys
- No IPs, no bandwidth, no traffic sold — you bring the egress sources
- Support: ulquiorra.sciffer4@gmail.com

## Pages

`index.html` (product + pricing), `terms.html`, `privacy.html`, `refund.html`,
`license.html` (delivery/activation), shared styles in `assets/site.css`.
