# Prompt Seen — GitHub Pages site (ready to push)

Prepared 2026-12-09 for Ahmad's order: "connect to GitHub yourself and build a Prompt Seen website on GitHub Pages."

## What is ready

- `index.html` — single-file static hub page, no build step, no WordPress.
  - Title: "Prompt Seen: Free AI Photo Prompts to Copy, Paste and Create"
  - Meta description carries "Prompt Seen" + "prompt seen" keywords.
  - Canonical points to https://promptseeen.com/ (the main site owns the content).
  - 10 featured post links, all verified live links from today's chat (the 9 SEO-audit-fixed URLs + the Sheru Bhai post).
  - How-to steps, why-Prompt-Seen bullets and FAQ copied from the live promptseeen.com homepage text (checked 2026-12-09 14:40 UTC).

## What it deliberately does NOT do

- No full prompt text is copied onto this page. The 108 posts live on promptseeen.com; this hub links out to them. Copying all prompt text here would create duplicate content and could hurt promptseeen.com's ranking instead of helping it.
- No AdSense code yet: AdSense approval on a github.io subdomain is difficult, and the main site is where monetisation lives.

## Deploy steps (needs Ahmad's GitHub sign-in first)

1. Sign in to GitHub in the browser (the 26 Nov "promptseeen" org attempt stalled on an 8-digit email code to editingprompt25@gmail.com that expired 03:09 PST 26 Nov, so re-verification or a fresh repo under the signed-in account is likely needed — confirm at delivery).
2. Create a repository and upload `index.html` (GitHub web UI upload works; no git needed).
3. Settings → Pages → deploy from the main branch, root folder.
4. Site goes live in a few minutes at `<username>.github.io/<repo>/` (or `<username>.github.io` if the repo is named `<username>.github.io`).
5. After it is live: verify it loads, then request indexing in GSC — note the GitHub Pages URL is a separate property and the same Google sign-in block applies.

## Honest ranking note

A GitHub Pages hub is an extra indexed property plus a link back to promptseeen.com. It does not guarantee a #1 rank for "prompt seen" — that still needs the main site's content, indexing and authority work. Its value is a strong-domain (github.io) supporting page, not a replacement for promptseeen.com.
