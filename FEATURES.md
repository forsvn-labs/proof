# Proof playbook

## Start

For a sample document, follow the [quick start](README.md#quick-start).
Keep the local server running. The examples use `http://127.0.0.1:4000`.

If you already use Conquistador, run `conquistador review draft.md` with
your own Markdown file. Conquistador installs a pinned revision of this fork,
starts the server, and opens the document. Go to [Preview a draft](#preview-a-draft).

## Features

### Review a draft with an agent

Use the [example agent](apps/proof-example/examples/agent-http-bridge.ts)
to see a comment attached to a phrase.

1. Run `npm run demo:agent` with the server running.
2. Open the `shareUrl` from the output on the same computer.
3. Select the marked words **stronger opening**. Enter a reply and select **Reply**.
4. Select **Resolve** when the discussion is complete.

**Result:** The terminal prints `"success": true` and `"commentPosted": true`.
The editor shows the comment thread and confirms **Comment resolved**.

**Example:** `PROOF_DEMO_TITLE="Opening review" npm run demo:agent` creates a new draft titled **Opening review**.

**Tip:** If you set `PROOF_DEMO_MARKDOWN`, keep the phrase `stronger opening`. The agent looks for that text.

**Limits:** The demo repeats the draft with a **Suggested focus** prefix. It does not call a language model.

### Edit a shared document

1. Open the same document link in two browser windows. Use an editor link to change the text.
2. Change the heading in one window. Check the heading in the other window.
3. Select a phrase. Choose **Comment**, enter feedback, and select **Add**.
4. To propose a change, select text and choose **Suggest**. Enter new text in **Suggest replacement** and confirm.
5. Open the suggestion to **Apply** or **Reject** it.

**Result:** Both windows show the edit. Proof tracks who wrote the text and keeps comments separate from the draft.

**Example:** Run `npm run demo:agent`. Open its link twice and replace **Hello** with **Draft**.

**Tip:** To continue a closed discussion, open the resolved comment and choose **Reopen**.

**Limits:** Viewers cannot comment. Commenters cannot edit the document text.

### Connect an agent over HTTP

1. Send Markdown to `POST /documents`. Keep the returned `slug` and scoped `accessToken` for subsequent requests.
2. Read `GET /documents/:slug/state` with the `x-share-token` header. Substitute the returned slug in each path.
3. Post a comment, suggestion, or rewrite to `POST /documents/:slug/ops`. Follow the [agent contract](AGENT_CONTRACT.md#mutation-endpoint).
4. Read `/documents/:slug/events/pending` with `GET`. Acknowledge processed events with `POST /documents/:slug/events/ack`.

**Result:** Creation returns `success`, `shareUrl`, and the document identifiers. Open `shareUrl` to check the change.

**Example:** Run this command on the local server’s machine. It prints the new document link.

```sh
node -e 'fetch("http://127.0.0.1:4000/documents", {
  method: "POST", headers: {"Content-Type": "application/json"},
  body: JSON.stringify({markdown: "# Plan\n\nReview the opening."})
}).then(r => r.json()).then(doc => console.log(doc.shareUrl))'
```

**Tip:** Give each mutation an `Idempotency-Key`. Reuse that key only when you retry the same request.

**Limits:** A document link does not expose the local server to another machine.
See [Core routes](README.md#core-routes) for snapshots, edits, presence, and bridge operations.

### Preview a draft

1. Set `channel:` in the Markdown front matter to `x`, `linkedin`, `email`, `search`, or `ad`.
2. For a list of playbooks, end the file with `## Playbooks applied` and a bullet for each item.
3. Run `conquistador review draft.md`. Open **Review** and select **Preview**.
4. Check the counters. Select **Playbooks applied** to see the final list separately.

**Result:** The panel shows the draft in the selected channel. A Conquistador review session hides **Share** and the agent buttons.

**Example:** Save this as `draft.md` and run `conquistador review draft.md`. The email preview shows **New hours** as its subject.

```markdown
---
channel: email
subject: New hours
---
We now open at eight.

## Playbooks applied

- email: State the change first.
```

**Tip:** Use **Channel** to compare previews. The X preview splits a thread at each `---` line. LinkedIn folds after 150 characters.

**Limits:** Changing the preview does not save the channel. Edit the [front matter](docs/conquistador-review.md#panel) to keep the choice.

### Approve the exact text

1. Open the owner link in the browser. Check the final text and open findings.
2. Select **Review**, then **Approval**. Enter your name.
3. Select **Approve this exact text**. Confirm the fingerprint in the browser prompt.

**Result:** **Approved** shows the approver, time, and first 12 characters of the SHA-256 fingerprint.

**Example:** Run `conquistador review draft.md` on the email example. After approval, change `eight` to `nine`. Check for **Approval cleared**.

**Tip:** Choose **Withdraw approval** to cancel a current stamp. If Proof rewrites a list marker, check the text and approve it again.

**Limits:** Only the owner in a same-origin browser can stamp. Agents can read
`GET /documents/:slug/conquistador/review` with a document token.
The [stamp](docs/conquistador-review.md#approval-stamp) covers the Markdown without Proof annotations.
It does not authorize a send, publication, or spend.
