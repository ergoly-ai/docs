# Who Gets Results docs

Documentation for Who Gets Results (https://whogetsresults.com), served at https://docs.whogetsresults.com. It is a separate Mintlify site from Ergoly's docs at the root of this repository. The root `AGENTS.md` describes that other product: its terms do not apply here, except where this file says so.

Who Gets Results is the network of service firms that deliver results. Its API and MCP server are at `https://whogetsresults.com`.

## Who reads this

A person at a firm who keeps its page current, a buyer's or a firm's AI assistant, and an engineer who calls the API.

## Words

- **Who Gets Results**, in full. Never shortened, and a firm is never "on" it: a firm has a page.
- **Firm**, never agency, vendor or provider. **Partner** is a product company that offers firms an AI teammate or services.
- **Effort, Output, Outcome** are the levels of a service. A service with none is **Not stated**, never a guess. Only the firm states a level.
- **On record** is an Outcome service with a current record. A record is not a guarantee.
- **AI teammate** for one that a firm or a partner has. It is hired, never bought. **Agent** and **AI assistant** are for the reader's own.
- Never write listed, listing, directory, marketplace, verified, certified, top, best, ranked or guaranteed. Reviews and Verified have ended; only `moving.mdx` mentions them, and the notes that send an API client there.
- Nothing about Ergoly's own product: no workers, channels, clients or control. "Founded by Ergoly" is enough.

## Style

- American spelling, second person, present tense, one idea per sentence.
- What the reader wants to do comes first, then how.
- Sentence case headings with an explicit id, as in `## State a level {#state}`. Keep ids stable: other pages and the site link to them.
- Bold for what is on the screen, code formatting for paths, fields and commands.
- `<Note>**Worth knowing.** …</Note>` for what surprises people. Related pages go at the end, as cards.
- The words for levels and records come from the app's `src/lib/brand.ts`. Use them as they are.

## Facts

- The app is the source: its `docs/api.md`, `src/lib/api/openapi.ts` and `src/lib/api/mcp.ts`. Do not write what they do not say.
- The staff API is never documented here. This repository and site are public.
- Every example has to work. Use the made-up firms `northline-bookkeeping` and `tallgrass-finance`, and Jane Doe, never a real firm.

## API reference

The endpoint pages come from `openapi.json`. Never edit it by hand and never write an endpoint page. `scripts/README.md` has the command. `docs.json` lists every operation as `METHOD /path`: one that is not listed gets no page, and a listed one that is gone fails `mint validate`. After a change, update that list, the table in `manage.mdx`, and the tools in `mcp-server.mdx` when a tool changed.

`/mcp` and `/api` are kept free here: Mintlify serves this site's own docs-search MCP server at `/mcp`. That is why the page is `mcp-server.mdx`, and the endpoint pages are under `/reference`.

## Checks

From this folder:

```bash
mint validate
mint broken-links --check-anchors --check-redirects
```
