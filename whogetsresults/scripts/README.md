# Refresh openapi.json

Run this in an up-to-date checkout of the app, with its dependencies installed. Replace the path with this folder's:

```bash
NODE_ENV=production bun --conditions react-server -e 'import { openapi } from "@/lib/api/openapi"; await Bun.write("<path to docs>/whogetsresults/openapi.json", JSON.stringify(openapi(), null, 2) + "\n")'
```

`openapi()` is the public document, the same one the site serves at https://whogetsresults.com/openapi.json. The staff API is a separate document and never comes here.

Check that `servers` in the new file says `https://whogetsresults.com`. Then, from the `whogetsresults` folder:

1. Add a new operation to its group in `docs.json`, and take out one that is gone.
2. A changed `summary` changes a page's address. Add a redirect in `docs.json` from the old one.
3. Run `mint validate` and `mint broken-links --check-anchors --check-redirects`.
