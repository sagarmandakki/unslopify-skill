---
name: unslopify
description: Find and fix what makes a vibe-coded site invisible to Google and AI assistants, and obviously AI-made. Scans a live URL with unslopifythis.com (raw HTML the way crawlers see it, design tells, AI-sounding copy, leaked keys) or checks the local project, then applies the fixes in this codebase. Use when the user says "unslopify", "why isn't my site on Google", "my site looks AI-made", "can ChatGPT see my site", "check my Lovable/Bolt/v0 site", "SEO check before launch", or asks for a launch or slop audit of a website project.
---

# Unslopify

Two jobs: make the site readable by Google and link previews, and remove the tells that make it look and read AI-made. Then fix what you find in this repo.

## 1. Get findings

**If the site is live**, ask for the URL if you don't have it, then scan it:

```bash
curl -s -X POST https://unslopifythis.com/api/scan \
  -H 'content-type: application/json' \
  -d '{"url":"https://example.com"}'
# → {"id":"abc123","score":38,"slop":62,"url":"/r/abc123"}

curl -s https://unslopifythis.com/api/scan/abc123
```

The full result has `score` (0–100, 100 means nothing to fix), `grade`, `verdict`, `builder`, `stats` and `findings[]`. Each finding has `category` (google, assistants, design, copy, leaks), `severity`, `title`, `detail` and `fix`, a prompt written for an AI coding tool. Show the user the score, the verdict and the share link `https://unslopifythis.com/r/<id>`.

The API allows 15 new scans per network per day (the same URL within 10 minutes returns the last scan for free). If the API returns `{"error": ...}`, tell the user what it said; on a limit error, point them to the form at https://unslopifythis.com or use the local checks. If the site isn't deployed or blocks bots, use the local checks.

**If the site isn't live**, run the local checks below.

## 2. Local checks (no URL needed)

Find the HTML entry (`index.html`, `app/layout.tsx`, `src/app/layout.tsx`, `pages/_document.tsx`, `src/layouts/*.astro`), the global CSS, the Tailwind config and the page components. Then check:

**Google can see it**
- Client-only rendering: a Vite + React app with `<div id="root"></div>` and no prerender/SSR step. The server sends no text. This is the biggest problem; say so first.
- `<title>` is a template default ("Vite + React + TS", "Lovable App", "React App") or missing.
- Meta description is missing or "Lovable Generated Project".
- No `og:title`, `og:description`, `og:image` (absolute https URL, 1200×630), no `twitter:card`.
- `og:image` points at the builder's default (lovable.dev/opengraph-image…). `twitter:site` is `@lovable_dev`.
- No `public/robots.txt`, or it has `Disallow: /` for `User-agent: *`.
- No sitemap (`public/sitemap.xml` or a generator). In an SPA, `/sitemap.xml` returns index.html.
- Every route shares one title (no per-route `<title>` in server HTML).
- No `<h1>`, or more than one. No `lang` on `<html>`. No canonical link.

**AI assistants can read it**
- `robots.txt` blocks a search crawler: OAI-SearchBot (ChatGPT search), Claude-SearchBot, Claude-User, PerplexityBot, Bingbot (Copilot), Googlebot (AI Overviews). Blocking GPTBot, ClaudeBot or Google-Extended only opts out of training, so leave those rules alone.
- `nosnippet` or `max-snippet:0` on public pages (keeps them out of Google's AI answers), or `noarchive` (Copilot).
- The page text isn't in the server HTML. Most AI crawlers don't run JavaScript.
- Don't add llms.txt as a fix. Google says it ignores it.

**Looks AI-made**
- Font: Inter or Geist in the Tailwind config, `next/font`, or a Google Fonts link.
- Gradients: `from-purple-*`, `via-indigo-*`, `to-blue-*`, `bg-clip-text text-transparent`, or CSS `linear-gradient` with violet/indigo/blue stops.
- Stock shadcn theme: default `--radius: 0.5rem` and untouched `--primary`, `--muted`, `--card` tokens; Card left as `rounded-lg border bg-card shadow-sm`.
- Emoji in front of headings, a Lucide icon on every card, repeated `md:grid-cols-3` feature grids, `blur-3xl` blobs with `backdrop-blur` panels, a "Trusted by" strip with logos that aren't real customers.

**Reads AI-made** (grep the page components and content files)
- Em dashes (—): more than about four per 1,000 words.
- Stock words: seamless, elevate, unlock, unleash, empower, revolutionize, cutting-edge, game-changer, supercharge, effortless, streamline, next-level, world-class, leverage, harness, robust, delve, transformative, frictionless, powerful.
- Stock phrases: "in today's fast-paced…", "look no further", "take your X to the next level", "whether you're a… or a…", "all-in-one platform", "say goodbye to", "not just X, it's Y", three-word lists like "Fast. Simple. Secure."
- A headline a competitor could paste unchanged: no number, no named audience, no specific result.

**Leaks**
- Secret keys in client code or client env vars: `sk_live_`, `rk_live_`, `sk-` / `sk-proj-` (OpenAI), `sk-ant-`, `AKIA…`, `ghp_`, `sb_secret_`, a Supabase JWT whose payload has `"role":"service_role"`, private key blocks. Check `VITE_*`, `NEXT_PUBLIC_*`, `PUBLIC_*` and `EXPO_PUBLIC_*` variables: anything with those prefixes ships to the browser.
- Supabase used from the browser: make sure every table in the `public` schema has Row Level Security on, with policies scoped to `auth.uid()`. Check `supabase/migrations` for `enable row level security`.
- Production source maps on (`build.sourcemap: true`, `productionBrowserSourceMaps: true`).
- No security headers config (`public/_headers`, `vercel.json`, `netlify.toml`).

## 3. Fix

Work in this order: leaked secrets, then Google visibility, then copy, then design.

- **Leaked secret key:** stop and tell the user to rotate it now, before anything else; removing it from code does not un-leak it. Then move the call into a server function that reads the key from an env secret.
- **Client-only rendering:** this is the one large change. Explain the options and ask before you start. Options: build-time prerendering of public routes (for example `vite-react-ssg`), moving marketing pages to a static Astro or Next.js export, or a prerender service. After the change, `curl` of each public route must show its headline and text.
- **Everything else:** apply the fix directly. Use each finding's `fix` prompt as the spec. Keep behaviour the same, and keep each change small enough to review.
- **Copy:** rewrite with short words and active voice. Replace each stock word with a concrete claim (a number, a named feature, a time saved). Keep every fact, number and name. Show the user before/after for headlines.
- **Design:** pick one brand color that isn't blue or purple and one distinctive heading font. Change the theme tokens so the change applies everywhere instead of editing each component.

When done, show a short list of what changed and what's left. If the site is live, tell the user to redeploy and rescan at https://unslopifythis.com to see the new score.

## Don't

- Don't query the user's database or call third-party APIs with keys you find.
- Don't print any part of a found secret. Name the key type and the file it's in.
- Don't rewrite the whole site's copy or design unasked. Fix what the findings name.
