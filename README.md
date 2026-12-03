# vuum.info

The index page at `https://vuum.info`: one static page that links to the
apps served at their own subdomains of `vuum.info`.

GitHub Pages serves it straight from `main` (no build and no workflow), with
`CNAME` naming the domain. Each app is in its own repository: most are
Amplify apps with a domain association for their label, and `gifget` is a
GitHub Pages site with `gifget.vuum.info` as its custom domain. This page only
links to them.

## Adding an app

Add an `<li>` to `index.html` once the app's address serves: its records are
published and its domain association is `AVAILABLE`.

## DNS, at ClouDNS

The apex points at GitHub Pages:

| Type | Host | Value |
|---|---|---|
| A | (apex) | 185.199.108.153, 185.199.109.153, 185.199.110.153, 185.199.111.153 |
| AAAA | (apex) | 2606:50c0:8000::153, 2606:50c0:8001::153, 2606:50c0:8002::153, 2606:50c0:8003::153 |
| TXT | `_github-pages-challenge-jerryaswell` | the value GitHub gives when the domain is verified in the account's Pages settings |

The verification record keeps anyone else's Pages site from claiming
`vuum.info` or one of its subdomains. Each app's own CNAME records come from
its repository's `terraform output dns_records`; `gifget`'s is a CNAME to
`jerryaswell.github.io`.

There is deliberately no `*` record: every app has its own named records.
