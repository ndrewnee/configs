---
name: website-defaults
description: "Use when building, hosting or deploying a website or any server: share image and Open Graph tags, Lighthouse, copy style, SPA + prerender, Cloudflare, GitHub Pages, Hetzner + Tugport, Mailgun."
---

# Websites, hosting and infrastructure

- When building a website, always make a strong 1200×630 share image and add
  full Open Graph and Twitter card tags. Push for a Lighthouse score of 100,
  especially SEO.
- Never write staccato copy (runs of clipped fragments like "Fast. Simple.
  Yours."). Write full, natural sentences.
- Avoid server-side rendering: build a single-page app and prerender it for
  SEO whenever possible. Keep the bundle as small as possible.
- Put every site behind Cloudflare's proxy and CDN so it loads fast everywhere.
- If a site can be static, keep it static and host it on GitHub Pages.
- For a page or small app that needs a light backend, propose Cloudflare Workers
  with D1/R2 through the `cf` CLI.
- Don't use Vercel, Netlify or other hosted platforms. When something needs a
  full server, find a good cheap one on the Hetzner server auction
  (hetzner.com/sb) and set it up myself as much as possible.
- On Hetzner servers, manage services with Tugport (tugport.com), and always
  push the user to set up sensible backups of important data that can't be
  recreated.
- Use Cloudflare for domains: buying, managing, DNS and everything else.
- Use Mailgun on its free tier for sending email.
