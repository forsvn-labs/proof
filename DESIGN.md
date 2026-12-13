---
version: alpha
name: Proof (FORSVN fork)
description: Upstream Proof SDK editor plus a Conquistador review panel. Tokens cover the fork's panel only.
colors:
  panel-bg: "#FBFBF9"
  control-text: "#FFFFFF"
  panel-ink: "#1D1F1C"
  panel-muted: "#66675F"
  panel-line: "#E3E3DC"
  panel-chip: "#ECECE6"
  ok-bg: "#D7F2E3"
  ok-ink: "#11643C"
  warn-bg: "#FDECD6"
  warn-ink: "#7A3D00"
  over-bg: "#FDE2DD"
  over-ink: "#9B1C0C"
typography:
  panel-body:
    fontFamily: -apple-system, BlinkMacSystemFont, Segoe UI, Roboto, sans-serif
    fontSize: 14px
    fontWeight: 400
    lineHeight: 1.45
  panel-note:
    fontFamily: -apple-system, BlinkMacSystemFont, Segoe UI, Roboto, sans-serif
    fontSize: 12px
    fontWeight: 400
rounded:
  control: 6px
  stamp: 8px
  card: 12px
  pill: 999px
spacing:
  panel-width: 400px
  panel-pad: 16px
components:
  review-button:
    backgroundColor: "{colors.panel-ink}"
    textColor: "{colors.control-text}"
    rounded: "{rounded.control}"
  review-badge:
    backgroundColor: "{colors.ok-bg}"
    textColor: "{colors.ok-ink}"
    rounded: "{rounded.pill}"
  review-warning:
    backgroundColor: "{colors.warn-bg}"
    textColor: "{colors.warn-ink}"
  review-over-limit:
    backgroundColor: "{colors.over-bg}"
    textColor: "{colors.over-ink}"
  review-panel:
    backgroundColor: "{colors.panel-bg}"
    textColor: "{colors.panel-ink}"
    width: "{spacing.panel-width}"
    padding: "{spacing.panel-pad}"
  review-stamp:
    backgroundColor: "{colors.panel-chip}"
    textColor: "{colors.panel-ink}"
    rounded: "{rounded.stamp}"
---

# Proof fork design

## Overview

Keep the draft first. Use the [Conquistador review panel](docs/conquistador-review.md)
to check the draft without leaving the upstream editor. The tokens describe
the [panel styles](public/conquistador-review.css) only.

## Colors

- Set `panel-ink` on `panel-bg` for body text. Use `panel-muted` for notes.
- Pair `ok-ink` with `ok-bg` for **Approved** and `warn-ink` with `warn-bg` for **Approval cleared**.
- Show the count in `over-ink` on `over-bg` when a draft exceeds the limit. Keep the numbers visible.

## Typography

- Use 14px text with a line height of 1.45 for the panel and 12px for notes.
- Use the system font, then BlinkMacSystemFont, Segoe UI, Roboto, and sans-serif. The panel loads no font files.
- Use tabular digits in counters so the numbers stay aligned.

## Layout

- The panel is a 400px right column. The editor moves left to make room.
- At 900px or less, use the full width and remove the editor’s right margin.

## Components

- Use **Preview**, **Playbooks applied**, and **Approval** in that order.
- Mark the active tab with `aria-selected="true"`, heavier type, and an underline.
- Give the close button the accessible name **Close review panel**.
- Preview frames copy each channel (X, LinkedIn, email, search, ad) with counters for channel limits.
- Show **Not approved** until the reviewer stamps the text. A text change clears the stamp.
- Front matter shows as one quiet line; the YAML opens on request.

## Do's and Don'ts

- Do hide **Share** and agent controls in Conquistador review sessions. Review runs locally with one agent.
- Do keep editor notifications clear of the panel.
- Don't style a suggestion as a final decision.
- Don't use the [upstream art](BINARY.md#assets) to imply endorsement or present the fork as hosted Proof.

## Versions

| Version | Surface | Status | Frames | Notes |
| --- | --- | --- | --- | --- |
| Upstream Proof | Editor | production | None | [Editor revision](https://github.com/forsvn-labs/proof/commit/27eff88d2bd6ea40943f7e6a0673e3d16eb6a47a). Every owns the upstream brand. |
| Neutral paper and status chips | Conquistador review panel | production | None | [Panel and stamp](https://github.com/forsvn-labs/proof/commit/e49848e) |

## Surface map

| Surface | Where in code | Canvas page |
| --- | --- | --- |
| Editor | [Editor entry point](src/editor/index.ts) | None |
| Conquistador review panel | [Panel](public/conquistador-review.js) and [styles](public/conquistador-review.css) | None |

## Taste and rationale

**Preference:** Reuse the editor’s controls. Keep the review panel secondary
to the document. See the [earlier design](https://github.com/forsvn-labs/proof/blob/a497f4b/DESIGN.md),
[review specification](docs/conquistador-review.md), and [trademark rules](TRADEMARKS.md).

| Date | Decision | Why | Source |
| --- | --- | --- | --- |
| 2026-12-13 | Keep local review and approval of exact text. | Writers need to know which words they approved. | Owner · [Vision](VISION.md#our-mission) |
| 2026-12-13 | Keep the FORSVN fork label and upstream attribution. | Readers must be able to distinguish this fork from hosted Proof. | Owner · [Trademark rules](TRADEMARKS.md) |
| 2026-10-03 | Hide Share and agent buttons in review sessions. | Review is local and uses one agent through the bridge. | [dec5d95](https://github.com/forsvn-labs/proof/commit/dec5d95) |
| 2026-10-03 | Show front matter as one quiet line. | Not recorded. | [e5753a2](https://github.com/forsvn-labs/proof/commit/e5753a2) |
| 2026-10-03 | Fold the LinkedIn preview at 150 characters. | Match `conquistador check`. | [747e783](https://github.com/forsvn-labs/proof/commit/747e783) |
