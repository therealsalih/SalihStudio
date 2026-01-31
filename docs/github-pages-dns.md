# GitHub Pages DNS records

Use the following DNS records at your domain registrar to point a root
domain (apex) at GitHub Pages:

## A records (IPv4)

- `185.199.108.153`
- `185.199.109.153`
- `185.199.110.153`
- `185.199.111.153`

## AAAA records (IPv6)

- `2606:50c0:8000::153`
- `2606:50c0:8001::153`
- `2606:50c0:8002::153`
- `2606:50c0:8003::153`

For `www` subdomains, use a CNAME record that points to your
GitHub Pages hostname (for example, `<username>.github.io`).
