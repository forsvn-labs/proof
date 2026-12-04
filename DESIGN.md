---
version: alpha
name: Proof (FORSVN fork)
description: Upstream Proof SDK editor plus a Conquistador review panel. Tokens cover the fork's panel only.
colors:
  panel-bg: "#FBFBF9"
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
  card: 12px
  pill: 999px
spacing:
  panel-width: 400px
  panel-pad: 16px
components:
  review-button:
    backgroundColor: "{colors.panel-ink}"
    textColor: "{colors.panel-bg}"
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
    textColor: "{colors.panel-muted}"
    rounded: "{rounded.control}"
---

# Proof fork design

Design judgment lives in [TASTE.md](TASTE.md). No Doop canvas: the fork has no
logo or marketing designs. The Proof logo, favicons, and share art in `public/`
are upstream Every assets ([TRADEMARKS.md](TRADEMARKS.md)).

## Overview

The upstream document-first editor stays as it is. The fork adds the
[Conquistador review panel](docs/conquistador-review.md). The tokens above
describe that panel only; its code is
[public/conquistador-review.css](public/conquistador-review.css).

## Layout

- The panel is a 400px right column. The editor moves left to make room.
- Below 900px the panel takes the full width.

## Components

- Tabs: Preview, Playbooks applied, Approval.
- Preview frames copy each channel (X, LinkedIn, email, search, ad) with counters for channel limits.
- The approval stamp is a quiet chip. Green means current; a text change clears it.
- Front matter shows as one quiet line; the YAML opens on request.

## Versions

| Name | Status | Doop frame |
| --- | --- | --- |
| Review panel (neutral paper, ink, status chips) | production | none |
| Upstream Proof brand (Every) | production, not owned | none |

## Surface map

| Surface | Version used | Use on |
| --- | --- | --- |
| Editor | Upstream Proof | |
| Conquistador review panel | Review panel | |
