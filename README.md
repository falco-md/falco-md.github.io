# Wilson Falco Neto — personal academic website

Plain HTML + CSS, no build step. Hosted free on GitHub Pages. Bilingual (PT/EN) with a selector in the top bar; it opens in the visitor's browser language and remembers their choice.

## Files
- `index.html` — the whole site (about, research, publications, experience, news, in brief, contact). Each text exists twice: `class="en"` and `class="pt"`. Edit both.
- `style.css` — layout and colours (Wilson Falco brand: mint, ink, green glow)
- `robots.txt`, `sitemap.xml` — help search engines find and index the site
- `llms.txt` — a plain summary for AI assistants (ChatGPT, Claude, Perplexity)
- `images/` — profile photo, institution logos, event photos and YouTube thumbnails

## Press coverage ("Na mídia / In the media")
- Each item links to the original page and repeats in the JSON-LD as a `NewsArticle` and in `llms.txt`. When a new article comes out, add it in all three places.

## SEO and AI-EO (what is already in place)
- Page title and description name the niche (burn and injury epidemiology, Brazil) and switch with the PT/EN button.
- `ProfilePage` structured data points Google to you as the main subject; all 16 papers are marked as `ScholarlyArticle` with you as author; Google Scholar is in `sameAs` and in Contact.
- Research cards and the FAQ state your key findings with numbers, which search engines and AI assistants can quote.
- Title, description, keywords and social preview tags (Open Graph, Twitter) in `<head>`
- Structured data (JSON-LD, schema.org): Person with LinkedIn/Instagram/YouTube in `sameAs`, awards and topics; main papers with DOIs; a short FAQ; press coverage as `NewsArticle` entries that mention the Person (also listed in `subjectOf`)
- "In brief" section with plain question-and-answer text that search engines and AI tools can quote
- `robots.txt`, `sitemap.xml` and `llms.txt`

The site address (https://falco-md.github.io/) is already set in `index.html`, the blog pages, `robots.txt`, `sitemap.xml` and `llms.txt`.

After publishing:
1. Google Search Console: add `https://falco-md.github.io/`, verify, and submit `sitemap.xml`.
2. Put the site link in your LinkedIn, Instagram and YouTube bios, and in ORCID/Lattes if you use them (links in both directions confirm it is you).
3. Update the publications and news when something new comes out; fresh pages rank better.

## Publish on GitHub Pages
1. Create a repository named exactly `falco-md.github.io`.
2. Upload these files to the `main` branch (keep the folders).
3. Settings → Pages → Source: "Deploy from a branch", branch `main`, folder `/ (root)`.
4. Wait a few minutes and open `https://falco-md.github.io`.

To edit later: change a file, commit, and the site updates.

## Blog
- `blog/index.html` lists the posts; each post lives in `blog/<slug>/index.html` (address `https://falco-md.github.io/blog/<slug>/`).
- Each post carries both languages, `BlogPosting` and `BreadcrumbList` structured data, article meta tags and a link to the paper's DOI. All posts are in `sitemap.xml` and `llms.txt`, and the home page shows them under "From the blog".
- Current posts (from published articles only): access to burn care in Brazil; Google searches and burn surveillance; burns in Peru meta-analysis; what is an academic health league.
- To add a post, copy one post folder, change the text, title, description, date and DOI, then add it to `blog/index.html`, the home page section, `sitemap.xml` and `llms.txt`.
