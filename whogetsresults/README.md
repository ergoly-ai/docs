# Who Gets Results docs

The documentation of [Who Gets Results](https://whogetsresults.com), served at https://docs.whogetsresults.com. It is a [Mintlify](https://mintlify.com) site of its own: this folder has its own `docs.json`, and shares nothing with Ergoly's docs at the root of the repository.

- Pages are MDX files, and the file path is the URL (`levels.mdx` is `/levels`).
- `openapi.json` is generated from the app. [scripts/README.md](scripts/README.md) has the command.
- `style.css` holds the brand's look on top of what `docs.json` can set.
- `logo/` holds files copied from the brand kit. `fonts/` holds Archivo and IBM Plex Mono as woff2, made from the app's TTF files without other changes, each with its license.

Writing rules are in [AGENTS.md](AGENTS.md).

## Working locally

From this folder:

```bash
mint dev
mint validate
mint broken-links --check-anchors --check-redirects
```

## How it is published

Two Mintlify projects read this repository. Ergoly's reads the root, and its `.mintignore` leaves this folder out. This site's project reads only this folder:

1. In Mintlify, add a new project connected to the `ergoly-ai/docs` repository.
2. In that project's **Git Settings**, set the branch to `main`, turn on **docs.json is in a subdirectory** and enter `/whogetsresults`, with no slash at the end.
3. In its publishing settings, add the domain `docs.whogetsresults.com`.
4. At the domain's DNS, add the two TXT records Mintlify shows. When both are confirmed, add a `CNAME` from `docs` to `cname.mintlify.builders`. In Cloudflare, set it to DNS only.

From then on, a push to `main` publishes both sites. Ergoly's site redirects its old `/network` addresses here, so this site has to be live before that change is on `main`.
