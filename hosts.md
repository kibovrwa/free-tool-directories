# Free static hosts for a tool's guide or docs page

Most directories in the main list want a page that explains what your tool does. If your product site is a single-screen tool, a separate long-form guide on a free static host is a simple way to give reviewers and readers that context. These hosts are free, need no credit card, and can be deployed from the command line.

| Host | Free? | Login needed? | Deploy from CLI | Custom root files (robots.txt, sitemap) | Notes |
|---|---|---|---|---|---|
| Cloudflare Pages (`*.pages.dev`) | Yes | Yes (Cloudflare account) | `wrangler pages deploy <dir>` | Yes | Each project gets its own subdomain; no injected badge or scripts |
| GitHub Pages (`<user>.github.io/<repo>`) | Yes | Yes (GitHub account) | `git push` + enable Pages | Yes, but crawlers only read the robots.txt at the host root | Project sites share the user subdomain |
| Cloudflare Workers (`*.workers.dev`) | Yes | Yes (Cloudflare account) | `wrangler deploy` with an `assets` directory | Yes | Static assets only, so no Worker code runs per request |
| memos.page | Yes | No | One `POST` of raw Markdown | No | Immutable; no edit after publishing; renders Markdown links as normal links |
| markdrop.in | Yes | No | `POST` to its documents API | No | Send Markdown, not a full HTML page: full HTML documents are only rendered client-side |
| pastehtml.assoli.site | Yes | No | `POST` of an HTML file | No | Each paste gets its own subdomain; keep the update token to edit later |
| deed.page | Yes | No (token returned on first publish) | `POST` of files to its sites API | Yes | Free sites show a small "Published with" badge; save the token, it is shown once |
| text.is | Yes | No | Web form (Markdown) with an optional custom URL and edit code | No | Markdown links render as normal links; keep the edit code to change the page later |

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
- [How to Open an MD File on Windows, Mac, ChromeOS or a Phone](https://open-md-file-guide.pages.dev/)
- [Markdown to PDF: Paper Size, Margins and Page Breaks That Behave](https://markdown-pdf-page-setup.pages.dev/)
- [Markdown to Word: Handing a .md Note to Someone Who Lives in Word](https://markdown-to-word-handoff.pages.dev/)
- [Mermaid Flowchart Syntax: A Practical Primer With Working Examples](https://mermaid-flowchart-primer.pages.dev/)
- [Markdown Tables to Excel or CSV: Getting Rows Out of a Note](https://markdown-table-to-excel.pages.dev/)
- [Math in Markdown: Writing Formulas With Dollar Signs and KaTeX](https://markdown-math-katex-notes.pages.dev/)
- [How to Read a Long Markdown Spec Without Losing Your Place](https://long-markdown-reading.pages.dev/)
- [README Checklist: Writing a Project README in Markdown That People Finish](https://readme-checklist-notes.pages.dev/)
- [Mermaid Sequence Diagrams for API Documentation](https://mermaid-sequence-api-docs.pages.dev/)
- [Markdown to HTML: Copying a Note Into a CMS, Email or Docs Site](https://markdown-to-html-notes.pages.dev/)
- [Turning an AI Assistant's Markdown Reply Into a Readable Document](https://ai-reply-markdown-cleanup.pages.dev/)
- [ChatGPT image metadata in a blog header or a slide](https://chatgpt-image-metadata-explained.pages.dev/)
- [How to check Content Credentials on an image a source sent you](https://check-content-credentials-guide.pages.dev/)
- [Use a metadata remover before the file goes live](https://ai-photo-metadata-remover-guide.pages.dev/)
- [AI info label on Instagram: a photographer's check before the upload](https://instagram-ai-info-label-guide.pages.dev/)
- [Remove metadata from PDF before a client or recruiter opens it](https://pdf-metadata-before-sending.pages.dev/)
- [Clean photo metadata before delivery to the client](https://photographer-delivery-metadata-checklist.pages.dev/)
- [Remove metadata from PNG before the handoff](https://png-metadata-chunks-guide.pages.dev/)
- [Remove XMP and IPTC metadata before a licensed file goes out](https://xmp-iptc-fields-explained.pages.dev/)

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
- [Printing a Markdown Note: Browser Print Dialog Settings Explained](https://kibovrwa.github.io/markdown-print-settings/)
- [Batch remove AI metadata across a catalog or a campaign set](https://kibovrwa.github.io/photo-metadata-removal-by-platform/batch-image-metadata-workflow/)
- [Remove C2PA from the box beside the pixels](https://kibovrwa.github.io/photo-metadata-removal-by-platform/c2pa-manifest-removal-notes/)
- [Remove metadata from HEIC photos before you send them](https://kibovrwa.github.io/photo-metadata-removal-by-platform/iphone-heic-location-cleanup/)
- [Does a Screenshot Remove AI Metadata From the File You Save?](https://kibovrwa.github.io/screenshot-vs-ai-metadata/)
- [Stable Diffusion PNG metadata on the copy you publish](https://kibovrwa.github.io/photo-metadata-removal-by-platform/sd-png-parameters-notes/)
- [Can you remove SynthID from a picture you already saved?](https://kibovrwa.github.io/photo-metadata-removal-by-platform/synthid-vs-metadata-notes/)

Cloudflare Workers (`*.workers.dev`, static assets from a Worker):
- [Caption templates for virtually staged listing photos](https://virtual-staging-caption-templates.phtechgroup.workers.dev/)
- [GitHub Flavored Markdown Cheat Sheet: Tables, Task Lists, Footnotes and Alerts](https://gfm-cheatsheet-notes.phtechgroup.workers.dev/)
- [Previewing Confidential Markdown Without Uploading It](https://private-markdown-preview.phtechgroup.workers.dev/)
- [Mermaid Gantt Charts for Small Project Plans](https://mermaid-gantt-plans.phtechgroup.workers.dev/)
- [Reading a Folder of Markdown Notes in the Browser](https://markdown-folder-reading.phtechgroup.workers.dev/)
- [Instagram still shows AI info: a checklist for a clean file](https://instagram-ai-label-still-showing.phtechgroup.workers.dev/)
- [Remove metadata from product images before a home shop lists them](https://product-photo-metadata-sellers.phtechgroup.workers.dev/)
- [Remove metadata from WebP before the page goes live](https://webp-metadata-cleanup.phtechgroup.workers.dev/)
- [Content Credentials for the photos you publish](https://content-credentials-primer.phtechgroup.workers.dev/)

No-login hosts (memos.page, markdrop.in, pastehtml.assoli.site, deed.page, text.is):
- [A Markdown Meeting Notes Template That Stays Readable](https://memos.page/cc192e4b-4776-4190-96ed-a7f64703545c)
- [SVG or PNG: Exporting Diagrams for Slides, Docs and Tickets](https://www.markdrop.in/aBuVdV3)
- [Code Blocks in Markdown: Fences, Language Tags and Long Lines in Print](https://stq7l6oocz9e.pastehtml.assoli.site)
- [Midjourney export metadata for a deck or a print shop](https://midjourney-download-metadata.deed.page/)
- [Remove metadata from a Word document before you attach it](https://word-doc-metadata-notes.deed.page/)
- [ComfyUI metadata sits in the PNG beside the picture](https://text.is/comfyui-workflow-metadata-in-png)
