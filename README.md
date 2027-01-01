# vuum.info

GitHub Pages serves the tool directory and [Crawlhouse](https://vuum.info/crawlhouse/) from `main`. The `CNAME` file sets the custom domain. The remaining tools run at their own subdomains.

## Updating Crawlhouse

The viewer is a static Vite build. In the Crawlhouse source checkout, use Node 24 and run the following commands.

```sh
npm ci --ignore-scripts
npm test
npm run build -- --base=/crawlhouse/
```

Copy the contents of `dist/` into `crawlhouse/` here, removing obsolete hashed assets. Keep the viewer's content security policy in a meta element immediately after the charset declaration. Use the source project's `csp.txt` without the header-only `frame-ancestors` directive. GitHub Pages serves the committed files directly.

Serve the repository root locally and open the Crawlhouse link from the index. Verify the model, assembly controls and parts list at phone and desktop widths. Publish the directory and any link change together.

## Adding an app

Add an `<li>` to `index.html`. For a separate subdomain, confirm that the address serves over HTTPS before linking to it. For an Amplify app, verify that the domain association is `AVAILABLE`.

## DNS, at ClouDNS

The apex points at GitHub Pages:

| Type | Host | Value |
|---|---|---|
| A | (apex) | 185.199.108.153, 185.199.109.153, 185.199.110.153, 185.199.111.153 |
| AAAA | (apex) | 2606:50c0:8000::153, 2606:50c0:8001::153, 2606:50c0:8002::153, 2606:50c0:8003::153 |
| TXT | `_github-pages-challenge-jerryaswell` | the value GitHub gives when the domain is verified in the account's Pages settings |

The verification record keeps anyone else's Pages site from claiming
`vuum.info` or one of its subdomains. The Amplify apps' CNAME records come from
its repository's `terraform output dns_records`; `gifget`'s is a CNAME to
`jerryaswell.github.io`.

There is deliberately no `*` record: every app has its own named records.
