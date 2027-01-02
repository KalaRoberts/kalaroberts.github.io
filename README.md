# Kala Roberts — Portfolio Site

[![Site quality checks](https://github.com/KalaRoberts/kalaroberts.github.io/actions/workflows/quality.yml/badge.svg)](https://github.com/KalaRoberts/kalaroberts.github.io/actions/workflows/quality.yml)

My professional portfolio: zero dependencies, zero hosting cost, and accessible to everyone.

🔗 **Live site:** https://kalaroberts.dev (the original https://kalaroberts.github.io address redirects here)  
🔗 **LinkedIn:** [kalaroberts](https://linkedin.com/in/kalaroberts)  
🔗 **Substack:** [@kalaroberts](https://substack.com/@kalaroberts)  
🔗 **GitHub:** [KalaRoberts](https://github.com/KalaRoberts)  
🔗 **Articles:** [Lessons Learned Building with Multiple AI Agents](https://www.linkedin.com/pulse/lessons-learned-building-multiple-ai-agents-kala-roberts-u3pce/) · [Lessons Learned Working at Amazon](https://www.linkedin.com/pulse/lessons-learned-working-amazon-14-years-kala-roberts/)

## The Problem

I wanted a portfolio site that tells my professional story in one place and that I can share with anyone, including people who don't have a LinkedIn account. I also wanted it to cost nothing to build and nothing to run. That gave me three requirements:

| Goal | How the site meets it |
|---|---|
| Zero cost to build | Hand-written HTML, CSS, and JavaScript; no paid themes, site builders, or frameworks |
| Zero operational cost | Free static hosting on GitHub Pages and the free tier of Cloudflare R2; no servers, databases, or build pipeline to maintain |
| Shareable with anyone | A public site with no sign-in or account required, usable by keyboard and screen reader |

## Architecture

```mermaid
flowchart LR
    V[Visitor] --> GP[GitHub Pages<br/>index.html + images]
    GP -->|on demand| R2[Cloudflare R2<br/>highlights video]
    GP -->|pageviews & vitals| CF[Cloudflare Web Analytics]
    GP -->|custom events| GA[Google Analytics 4]
    C[Search engines &<br/>AI crawlers] --> META[JSON-LD · sitemap.xml<br/>robots.txt · llms.txt]
```

- **One page, one file:** HTML, CSS, and vanilla JavaScript live in a single `index.html`
- **Hosting:** GitHub Pages serves the repo root on `main`; every push redeploys in a minute or two
- **Media:** the ~20 MB highlights video is served from Cloudflare R2 on the custom domain `media.kalaroberts.dev`, not the repo
- **Sections:** intro, career highlights, passion projects, experience, recommendations, perspectives, and hobbies (including an interactive art gallery)

## Key Decisions & Trade-offs

| Decision | Alternative considered | Why | Trade-off accepted |
|---|---|---|---|
| Single-file static site | React/Next.js or a site builder | A one-page site doesn't need a framework; nothing to build, patch, or upgrade, and anyone can audit it in one file | ~21 KB of inline CSS makes the file long; acceptable at this size |
| Native `<dialog>` and `<details>` | A JS modal/accordion library | The video and art popups and the expandable cards get built-in focus handling, Esc to close, and screen-reader behavior with zero runtime JS/CSS frameworks or build dependencies | Fewer animation options |
| Video on Cloudflare R2 | Keeping the MP4 in the repo, or YouTube | Keeps the deployed site small, and avoids a third-party player, ads, and recommended videos | One more service to manage |
| Hand-written GA4 events | Google Tag Manager | One small delegated listener covers every interaction, with no extra container to load or configure | New events need a code change |
| Layered docs (README → `llms.txt` → `llms-full.txt`) | README only | People, search engines, and AI tools each get the right level of detail | Three files to keep in sync on every content change |

## Measuring Success

Cloudflare Web Analytics tracks cookie-free pageviews, visits, and Core Web Vitals, while Google Analytics 4 tracks these custom events, each chosen to answer a specific question:

| Event | Question it answers |
|---|---|
| `card_open`, `outbound_click` | Which projects and articles do visitors actually open? |
| `experience_expand` | Which roles get read in detail? |
| `video_play` | Does the highlights reel earn attention? |
| `art_view` | Do visitors engage with the personal side of the page? |
| `nav_click` | Which sections do visitors jump to first? |

## Accessibility, Performance & Discoverability

- **Accessibility:** semantic landmarks, a single `<h1>`, keyboard-focusable links and expandable cards with visible focus rings, native `<dialog>` popups that close with Esc, move focus into the popup when it opens, and return it to the link or painting that opened it, `aria-label`s on icon links and modals, descriptive `alt` text (carried into the art popup), and a canvas animation that draws a single static frame when `prefers-reduced-motion` is set and pauses in background tabs
- **Performance:** mobile-first layout, lazy-loaded images, system fonts, and a video that downloads nothing until its modal is opened (`preload="none"`)
- **Discoverability:** canonical URL, Open Graph and Twitter cards with a custom 1200×630 share image, JSON-LD `ProfilePage` structured data, `sitemap.xml`, `robots.txt`, `llms.txt` summaries for AI tools, and Google Search Console verification

## Lighthouse Scores

| Performance | Accessibility | Best Practices | SEO | Agentic Browsing |
|:---:|:---:|:---:|:---:|:---:|
| 100 | 100 | 100 | 100 | 3/3 |

Mobile and desktop scores from [PageSpeed Insights](https://pagespeed.web.dev/report?url=https://kalaroberts.dev/), January 1, 2027. Run the test yourself with that link to see current results. Lighthouse also runs on every push through the GitHub Actions quality checks. Agentic Browsing is a newer Google category that checks how well AI agents can read the site, including its `llms.txt`.

## Known Limitations & What's Next

- **HTML validation:** the `element-permitted-content` rule is turned off. The art gallery and the Experience cards put block elements inside clickable buttons and expandable summaries. Browsers and screen readers handle this correctly, so I chose not to restructure working, accessible markup just to satisfy a strict rule.

## Repository Structure

```text
index.html                       The entire site: HTML, CSS, and JS inline
kala-headshot.jpg                Hero headshot
og-card.jpg                      1200×630 social share card
kala-highlights-poster.jpg       Poster frame for the video player
ai-agents-banner.webp / .jpg     Banner for the Building with AI Agents card (WebP with JPEG fallback)
ai-agents-banner-mobile.webp / .jpg  Phone crop of the AI agents banner (headline only)
article-banner.webp / .jpg       Banner for the Writing & Reflections card (WebP with JPEG fallback)
article-banner-mobile.webp / .jpg  Phone crop of the banner (headline only)
leadership-principles-thumb.webp / .jpg  Thumbnail for the Amazon Project Highlights card (WebP with JPEG fallback)
leadership-principles-thumb-mobile.webp / .jpg  Phone crop of the thumbnail
art-*.jpg                        Art gallery images
favicon.ico / *.png              Site icons
sitemap.xml                      Sitemap for search engines
robots.txt                       Crawler rules (allows all, points to the sitemap)
llms.txt                         Concise site summary for AI tools
llms-full.txt                    Full-content version for AI tools
```

The highlights video (`kala-highlights.mp4`) is hosted on Cloudflare R2 at `https://media.kalaroberts.dev/kala-highlights.mp4`, not in this repo.

## Run Locally

Open `index.html` in any web browser. No server or build step needed.

## License

Site code is free to reference. All written content, images, and artwork © Kala Roberts.
