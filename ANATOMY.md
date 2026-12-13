# Anatomy

The [FORSVN fork](https://github.com/forsvn-labs/proof) serves a Markdown
editor and an agent API on `127.0.0.1`. Conquistador opens the draft in a
browser. The reviewer can approve one version of the text.

## Stack

The [npm lockfile](package-lock.json) covers the root, packages, and example
app. Use it for exact versions and transitive dependencies. The root has no
Node engine pin. The locked SQLite binding excludes Node 18.

| ID | Version | Job | Source |
| --- | --- | --- | --- |
| `runtime:node` | 22 or 24 | Run the server and build scripts with a supported SQLite binding | [Scripts](package.json#L11), [engines](package-lock.json) |
| `manager:npm` | managed | Install workspaces and run scripts | [Workspaces](package.json#L7) |
| `npm:typescript` | 5 | Type-check editor and server code | [Dev dependencies](package.json#L62) |
| `npm:tsx` | 4 | Run the TypeScript server, tests, and demo | [Scripts](package.json#L14), [demo](apps/proof-example/package.json#L8) |
| `npm:vite` | 5 | Serve the development editor and bundle the web app | [Manifest](package.json#L63), [config](vite.config.ts) |
| `cli:git` | managed | Read the commit for the build manifest | [Build script](scripts/finalize-web-build.mjs#L14) |
| `cli:bash` | managed | Run the supplied [pre-write](server/resources/proof-pre-write.sh) and post-write hooks | [Post-write](server/resources/proof-post-write.sh) |
| `runtime:python` | 3 | Extract file paths from the hook input | [Pre-write](server/resources/proof-pre-write.sh#L10) |
| `cli:grep` | managed | Detect Proof annotations before a file write | [Pre-write](server/resources/proof-pre-write.sh#L38) |
| `cli:cat` | managed | Read the hook input and print the rejection message | [Pre-write](server/resources/proof-pre-write.sh#L4) |
| `npm:@proof/agent-bridge` | 0.1.0 | Connect the example agent to the local API | [Example](apps/proof-example/package.json#L11), [client](packages/agent-bridge/package.json) |
| `npm:express` | 5 | Route document, agent, and review requests | [Manifest](package.json#L40) |
| `npm:better-sqlite3` | 12 | Store documents and events in SQLite | [Manifest](package.json#L39), [database](server/db.ts) |
| `npm:ws` | 8 | Handle WebSocket traffic at `/ws` | [Manifest](package.json#L48) |
| `npm:@hocuspocus/server` | 2 | Run the embedded collaboration service | [Manifest](package.json#L25), [runtime](server/collab.ts) |
| `npm:@hocuspocus/provider` | 2 | Connect browser sessions to the service | [Manifest](package.json#L24), [client](src/bridge/collab-client.ts) |
| `npm:yjs` | 13 | Merge concurrent document changes | [Manifest](package.json#L52) |
| `npm:y-prosemirror` | 1 | Connect Yjs to ProseMirror | [Manifest](package.json#L50) |
| `npm:y-protocols` | 1 | Track connected editors and their selections | [Lock](package-lock.json#L6428), [editor](src/editor/index.ts#L37) |
| `npm:lib0` | 0.2 | Encode collaboration messages | [Lock](package-lock.json#L3547), [editor](src/editor/index.ts#L38) |
| `npm:@milkdown/core` | 7 | Create the Markdown editor | [Manifest](package.json#L26) |
| `npm:@milkdown/kit` | 7 | Provide schema and selection utilities | [Manifest](package.json#L27) |
| `npm:@milkdown/prose` | 7 | Supply document types and table operations | [Lock](package-lock.json#L1342), [tables](src/editor/plugins/table-keyboard.ts) |
| `npm:@milkdown/transformer` | 7 | Parse and serialize Markdown on the server | [Lock](package-lock.json#L1376), [parser](server/milkdown-headless.ts) |
| `npm:@milkdown/plugin-clipboard` | 7 | Handle clipboard events | [Manifest](package.json#L28) |
| `npm:@milkdown/plugin-collab` | 7 | Connect the editor to shared state | [Manifest](package.json#L29) |
| `npm:@milkdown/plugin-cursor` | 7 | Show cursor positions | [Manifest](package.json#L30) |
| `npm:@milkdown/plugin-history` | 7 | Support undo and redo | [Manifest](package.json#L31) |
| `npm:@milkdown/plugin-listener` | 7 | Notify the editor of changes | [Manifest](package.json#L32) |
| `npm:@milkdown/plugin-prism` | 7 | Provide code highlighting for Milkdown | [Manifest](package.json#L33) |
| `npm:@milkdown/preset-commonmark` | 7 | Define standard Markdown elements | [Manifest](package.json#L34) |
| `npm:@milkdown/preset-gfm` | 7 | Add GitHub Markdown elements | [Manifest](package.json#L35) |
| `npm:@milkdown/theme-nord` | 7 | Style the editor | [Manifest](package.json#L36) |
| `npm:prismjs` | 1 | Highlight code syntax | [Manifest](package.json#L41) |
| `npm:remark-frontmatter` | 5 | Parse front matter | [Manifest](package.json#L42) |
| `npm:remark-gfm` | 4 | Process GitHub Markdown | [Manifest](package.json#L43) |
| `npm:unified` | 11 | Compose Markdown processors | [Lock](package-lock.json#L5660), [tests](src/tests/remark-test.ts) |
| `npm:remark-parse` | 11 | Convert Markdown into syntax trees | [Lock](package-lock.json#L5122), [tests](src/tests/frontmatter.test.ts) |
| `npm:remark-stringify` | 11 | Convert syntax trees back to Markdown | [Lock](package-lock.json#L5138), [tests](src/tests/frontmatter.test.ts) |
| `npm:beautiful-mermaid` | 1 | Render Mermaid diagrams as SVG | [Manifest](package.json#L38), [plugin](src/editor/plugins/mermaid-diagrams.ts) |
| `npm:web-haptics` | 0.0.6 | Provide touch feedback | [Manifest](package.json#L45) |
| `npm:satori` | 0.24 | Compose SVG share previews | [Manifest](package.json#L44), [preview](server/share-preview.ts) |
| `npm:@resvg/resvg-js` | 2 | Convert share previews to PNG | [Manifest](package.json#L37) |
| `npm:@aws-sdk/client-s3` | 3 | Upload HTML snapshots only when configured | [Manifest](package.json#L21), [snapshot](server/snapshot.ts) |
| `npm:@types/better-sqlite3` | 7 | Type SQLite queries | [Dev dependencies](package.json#L56) |
| `npm:@types/express` | 5 | Type HTTP routes | [Dev dependencies](package.json#L57) |
| `npm:@types/node` | 20 | Type Node APIs | [Dev dependencies](package.json#L58) |
| `npm:@types/prismjs` | 1 | Type syntax highlighting | [Dev dependencies](package.json#L59) |
| `npm:@types/ws` | 8 | Type WebSocket handlers | [Dev dependencies](package.json#L60) |

The manifest also lists these packages. No direct import appears in the editor or server.

| ID | Version | Job | Source |
| --- | --- | --- | --- |
| `npm:@fontsource/ibm-plex-sans` | 5 | IBM Plex Sans font files | [Manifest](package.json#L22) |
| `npm:@handlewithcare/prosemirror-suggest-changes` | 0.1 | ProseMirror suggestions | [Manifest](package.json#L23) |
| `npm:wink-eng-lite-web-model` | 1 | English language model for wink | [Manifest](package.json#L46) |
| `npm:wink-nlp` | 2 | Text analysis | [Manifest](package.json#L47) |
| `npm:y-indexeddb` | 9 | Local Yjs storage in IndexedDB | [Manifest](package.json#L49) |
| `npm:y-websocket` | 3 | Alternative Yjs transport | [Manifest](package.json#L51) |
| `npm:zod` | 3 | Schema validation | [Manifest](package.json#L53) |

## Map

- [SDK workspaces](packages/) expose `doc-core`, `doc-editor`, `doc-server`, `doc-store-sqlite`, and `agent-bridge`. Start with the [agent demo](apps/proof-example/).
- [Editor](src/editor/index.ts) mounts the browser editor. See [UI controls](src/ui/) and the [review panel](public/conquistador-review.js).
- [Server](server/index.ts) mounts [document routes](server/routes.ts), [agent operations](server/agent-routes.ts), and the [bridge](server/bridge.ts).
- [Document engine](server/document-engine.ts) handles document changes. [Review routes](server/conquistador-review.ts) compare the current text with the stamp.
- [Tests](src/tests/) cover the bridge client and document routes.

## How it connects

```mermaid
flowchart LR
  writer["Writer"] -->|opens Markdown| cli["Conquistador"]
  cli -->|starts local server| api["Express"]
  cli -->|posts findings as comments| api
  api -->|serves document| editor["Browser editor"]
  editor -->|shows preview| writer
  writer -->|confirms exact text| panel["Review panel"]
  panel -->|sends fingerprint| review["Review routes"]
  review -->|stores stamp| db[("SQLite")]
  review -->|returns approval state| panel
```

```mermaid
flowchart LR
  src["Editor source"] -->|Vite build| dist["Web bundle"]
  dist -->|document page| browser["Browser"]
  browser <-->|Yjs updates over /ws| sync["Hocuspocus"]
  browser -->|saves theme| local[("Local storage")]
  sync -->|persists edits| db[("SQLite")]
  agent["Agent bridge"] -->|operations| engine["Document engine"]
  engine -->|writes changes| db
  db -->|document text| snapshots["HTML snapshots"]
  snapshots -->|optional upload| bucket["S3-compatible store"]
```

| Caller | Destination | Data or action | Account |
| --- | --- | --- | --- |
| Conquistador | `npm:express` | Create a document with `ownerId: "conquistador:review"`. Post findings as `ai:conquistador-check` to `/documents/:slug/ops`. | none |
| Browser | `npm:@hocuspocus/server` | Exchange Yjs updates through `/ws` | none |
| Review panel | `npm:express` | Submit the owner’s stamp from the same origin | none |
| Agent | `npm:express` | Read review state and pending events with document access | none |
| Server | `npm:better-sqlite3` | Save document state, events, and stamps locally | none |

## Run

- **Start:** Follow the [quick start](README.md#quick-start). `GET /health` on port 4000 returns `"ok":true`. Use `npm run dev` for the live editor on port 3000.
- **Verify:** Run `npm test`. Both the bridge and route tests must pass. Run `npm run build` and check `dist/web-artifact-manifest.json` for `commitSha`.
- **Ship:** Conquistador pins a commit of the fork. Check the pin and open a [sample review](FEATURES.md#preview-a-draft) before reporting an integration. Track public releases separately in the [changelog](CHANGELOG.md).

## Accounts

Local review needs no external account. Document links control access.
Only an owner link in the browser can stamp approval.
[Conquistador](docs/conquistador-review.md#local-only) starts without cloud settings.
Leave `SNAPSHOT_S3_BUCKET` unset to keep snapshots local.

## Sources

- [Review specification](docs/conquistador-review.md): update it with the panel and routes.
- [Agent contract](AGENT_CONTRACT.md) and [core routes](README.md#core-routes): use these for public integrations. The server also mounts hosted compatibility routes.
- [Upstream Proof SDK](https://github.com/EveryInc/proof-sdk): compare changes before an upstream update.
- [Original assets](BINARY.md#assets), [license](LICENSE), [notice](NOTICE), and [trademark rules](TRADEMARKS.md): check attribution before reusing upstream material.
