# Free static hosts for a tool's guide or docs page

Most directories in the main list want a page that explains what your tool does. If your product site is a single-screen tool, a separate long-form guide on a free static host is a simple way to give reviewers and readers that context. These hosts are free, need no credit card, and can be deployed from the command line.

| Host | Free? | Login needed? | Deploy from CLI | Custom root files (robots.txt, sitemap) | Notes |
|---|---|---|---|---|---|
| Cloudflare Pages (`*.pages.dev`) | Yes | Yes (Cloudflare account) | `wrangler pages deploy <dir>` | Yes | Each project gets its own subdomain; no injected badge or scripts |
| GitHub Pages (`<user>.github.io/<repo>`) | Yes | Yes (GitHub account) | `git push` + enable Pages | Yes, but crawlers only read the robots.txt at the host root | Project sites share the user subdomain |

## What a good guide page looks like

- One topic per page, written for the person holding the problem, not for search engines.
- 900–1,500 words, a short FAQ, and one or two links to the matching page of your tool.
- No tracking scripts are needed; a canonical tag pointing at itself and a sitemap are enough.

## Example guide pages

Cloudflare Pages:
- [Verbal Comprehension Index: What the Words Row Means on a WISC-V or WAIS Report](https://verbal-comprehension-index-guide.pages.dev/)
- [Reading a fluid reasoning index after the report comes home](https://fluid-reasoning-index-guide.pages.dev/)
- [What the processing speed index is asking when your child is timed](https://processing-speed-index-guide.pages.dev/)
- [What the working memory index shows a parent](https://working-memory-index-guide.pages.dev/)
- [Visual Spatial Index on a WISC-V Report: Blocks, Pieces, and the Other Four Scores](https://visual-spatial-index-guide.pages.dev/)
- [Reading a perceptual reasoning index when the WAIS-IV shows four scores](https://perceptual-reasoning-index-guide.pages.dev/)
- [When a block design score is the line someone circled](https://wisc-v-block-design-guide.pages.dev/)
- [How a matrix reasoning score fits the missing piece](https://matrix-reasoning-score-guide.pages.dev/)
- [What the visual puzzles score shows a parent on a WISC or WAIS report](https://visual-puzzles-index-guide.pages.dev/)
- [MLS virtual staging rules: how to read the ARMLS, CRMLS and CVR MLS wording](https://mls-virtual-staging-label-wording-guide.pages.dev/)
- [Is virtual staging legal? What a listing agent should check before publishing](https://virtual-staging-legal-checks-for-agents.pages.dev/)
- [Virtual staging software checklist: what to compare before you choose a tool](https://virtual-staging-tool-comparison-notes.pages.dev/)
- [Altered-photo watermark notes for Arizona listings](https://arizona-altered-photo-watermark-notes.pages.dev/)
- [California AB 723 and listing photos: a pre-publish checklist](https://california-ab723-photo-checklist.pages.dev/)

GitHub Pages:
- [Preparing the parent meeting for a fluid reasoning index](https://kibovrwa.github.io/fri-classroom-notes/)
- [Your verbal comprehension index, read without the old report card](https://kibovrwa.github.io/vci-parent-reading-notes/)
- [A processing speed index on an adult WAIS, read for the work week](https://kibovrwa.github.io/psi-timed-work-notes/)
- [What tutors watch for when the working memory index runs low](https://kibovrwa.github.io/wmi-instruction-notes/)
- [What a visual spatial index means for hands-on building](https://kibovrwa.github.io/vsi-hands-on-notes/)
- [A perceptual reasoning index beside a newer report in the family](https://kibovrwa.github.io/wais-pri-profile-notes/)
- [Notes on the CVR MLS "virtually staged" wording](https://kibovrwa.github.io/cvr-mls-virtually-staged-notes/)
- [Staged kitchen photos: what has to stay as photographed](https://kibovrwa.github.io/staged-kitchen-photo-limits/)
- [Free staging previews: what to judge before you pay](https://kibovrwa.github.io/free-staging-preview-notes/)

Cloudflare Workers (`*.workers.dev`, static assets from a Worker):
- [Caption templates for virtually staged listing photos](https://virtual-staging-caption-templates.phtechgroup.workers.dev/)
