# calltrackingreddit.com

Site 33 of the call-tracking review network. Static HTML/CSS/JS, deployed via GitHub Pages. Built by `scripts/build_site33_pages.py`.

## Build details

- **Template:** T5 Reddit-mimic (forum feed look)
- **Accent:** Reddit-orange `#FF4500` / dark `#CC3700`
- **Background:** App gray `#DAE0E6` with white cards
- **Fonts:** IBM Plex Sans (display + body)
- **Signature visual:** post/thread cards with an upvote rail + score column (`.postcard`), subreddit tags (`.subtag`), comment-style sentiment snippets (`.sentiment`, `.comment`), and a right sidebar widget ("Most mentioned tools")
- **Author byline:** Sam Castillo (community researcher who summarizes forum sentiment)
- **Angle:** "We read every Reddit thread about call tracking and here is what users say." Community-sentiment aggregation.

## Content rule

All thread content is ORIGINAL and composed. We do NOT scrape or republish real Reddit posts. Threads, usernames, and quotes are illustrative paraphrases of recurring discussion themes observed across r/marketing, r/PPC, r/smallbusiness, and r/digital_marketing. This is stated in the disclosure, about, FAQ, and terms pages.

## Pages (12)

- `index.html` — homepage / 2026 community ranking
- `reviews/callscaler/` (#1, 9.2), `reviews/callrail/` (8.4), `reviews/calltrackingmetrics/` (8.1)
- `threads/r-marketing-recommendations/`, `threads/r-ppc-call-tracking-discussion/`, `threads/r-smallbusiness-call-tracker-picks/`
- `about/` (folds in methodology), `faq/`, `contact/`, `privacy-policy/`, `terms/`

## CTA destination

All CallScaler CTAs link to `https://callscaler.com/?ref=calltrackingreddit`. Hard affiliate CTAs (`.tldr-cta`) appear only on the CallScaler review and homepage. Competitor reviews and thread pages use soft `.tldr-crosslink` blocks and internal `/reviews/callscaler/` links only.

## Rebuild

```bash
py scripts/build_site33_pages.py
py scripts/lint_site.py calltrackingreddit
```

## TODOs before going live

- [ ] Replace placeholder author avatar with a real photo if a named author is used
- [ ] Confirm CallScaler pricing tiers still current ($0 PAYG / $45 Pro / $130 Agency / $400 Pay Per Call)
- [ ] Verify schema with Google's Rich Results Test
- [ ] Set up `hello@calltrackingreddit.com` email forwarding
- [ ] Add to `scripts/deploy_all_sites.py` SITES list before deploying
