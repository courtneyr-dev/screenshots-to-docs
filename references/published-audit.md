# Published-docs audit

Read-only inventory of screenshots already published on a docs site. It needs no config, Chrome profile, or Figma, and it changes nothing. Use it before deciding which shots to recapture.

1. **List pages from two sources and report both counts.** Fetch `/sitemap.xml`, then crawl in-page links from the section index pages and any page names in the ticket. The sitemap is a lower bound: on docs.p1.pantheon.io it held 36 of 84 pages and omitted both pages the ticket named.
2. **Scan the rendered DOM, not raw HTML.** Images render client-side, so a raw-HTML fetch finds none. Load each path in a same-origin iframe, wait 2-3 seconds, set `loading='eager'` on its images, then record each `img` `src`, `alt`, `naturalWidth`, and rendered width. Batch about 40 pages per call to stay under the 45-second tool timeout, and poll a result stored on `window`.
3. **Check alt text.** Flag empty alt, alt that says "N numbered areas" with N below 2 (a lone-1 candidate), alt over 250 characters, and alt that starts "screenshot of".
4. **Check kit color by viewing the image.** Pixel sampling across origins fails on the media CDN (CORS). Report "observed, not measured" unless a zoomed screenshot supports the claim.
5. **Report one table:** page, image count, alt state, native and rendered width, with the sitemap count and crawl count stated. Mark pages or states you couldn't open as blocked, not checked.

Open the origin in the built-in browser pane first; see `references/safety.md`, "Bot protection".
