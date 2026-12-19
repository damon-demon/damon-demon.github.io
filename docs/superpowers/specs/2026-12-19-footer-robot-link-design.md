# Footer robot link to the LLM review site

## Goal

A small, low-key icon link in the homepage footer, for the owner's own use, pointing to the LLM interview-review site (`/llm-knowledge/`). It should read as a decorative mark, not as a call to action.

## Design

- **Place:** `index.html` footer, between `© 2026 Yimeng Zhang` and `Last updated Oct 2026`. The footer is a flex row with `space-between`, so the icon sits in the middle; on phones (≤ 720px) the footer stacks and the icon sits between the two lines.
- **Icon:** a line-drawn robot (square head, antenna, two eyes) in a 24×24 viewBox, drawn like the hero icons (`fill: none`, `stroke: currentColor`, width 1.5, round caps and joins), shown at 13px.
- **Colour:** `var(--muted)` at 55% opacity; on hover and keyboard focus, `var(--accent)` at full opacity (the hero icons' hover colour).
- **No tooltip:** no `title`. `aria-label="LLM notes"` for screen readers.
- **Tap area:** transparent padding around the icon, so it is easy to tap on a phone without looking bigger.
- **Link:** `href="/llm-knowledge/"`, `target="_blank"`, `rel="noopener nofollow"` (`nofollow` so search engines do not follow it).

## Scope

`index.html` (one link) and `style.css` (a few rules after `.footer`). Nothing else changes. The review site stays public; the link only makes it hard to notice, not private.

## Check

Local server on 127.0.0.1 only; screenshots of the footer at 1280 and 390 wide, idle and hovered; the live `https://damon-demon.github.io/llm-knowledge/` answers 200. Push to `main` only after the owner has seen the screenshots.
