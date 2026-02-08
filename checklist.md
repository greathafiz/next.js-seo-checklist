
# Next.js SEO Checklist

  

A checklist to follow every time you build a new Next.js site or app that needs to rank.

  

---

  

## 1. Technical Foundation

  

### Domain & Hosting

- [ ] Set up your domain and hosting (e.g., Vercel)

- [ ] Ensure only one version of your site is live (www or non-www)

- [ ] Set up a **308 permanent redirect** from the non-preferred version to the preferred one (not 307)

  

### robots.txt

- [ ] Create a `robots.txt` at the root of your site

- [ ] Block routes that should not be crawled (e.g., `/api`, `/admin`)

- [ ] Add your `Sitemap` URL at the bottom pointing to your `sitemap.xml`

  

### Sitemap

- [ ] Create `app/sitemap.ts` listing all your static pages

- [ ] Set appropriate `changeFrequency` and `priority` for each page

- [ ] If you have dynamic pages (e.g., blog posts), add them manually as they're created

- [ ] Do NOT include `not-found`, `error`, or `loading` pages

  

### Meta Tags & Metadata

- [ ] Set a unique `<title>` for every page (60 chars or less)

- [ ] Set a unique `<meta description>` for every page (150-160 chars)

- [ ] Use Next.js `metadata` export or `generateMetadata` for dynamic pages

- [ ] Add Open Graph (`og:`) tags for social sharing

- [ ] Add Twitter Card tags

  

### Structured Data (Schema Markup)

- [ ] Add **Organization** schema on your homepage

- [ ] Add relevant schema per page type:

-  `Article` or `BlogPosting` for blog posts

-  `HowTo` for how-to guides

-  `FAQPage` for pages with FAQs

-  `BreadcrumbList` if you use breadcrumbs

- [ ] Validate your schema using [Google's Rich Results Test](https://search.google.com/test/rich-results) or 

- [ ] Make sure types match (e.g., `width`/`height` in `ImageObject` should be strings, not numbers)

  

### Core Web Vitals

- [ ] Use `next/image` for all images — always specify `width`, `height`, and `alt`

- [ ] Add `priority` prop to your LCP image (hero/above-the-fold image)

- [ ] Use `next/font` for font loading (avoids render-blocking)

- [ ] Use `next/script` with `strategy="afterInteractive"` for third-party scripts (e.g., Google Analytics)

- [ ] Use `dynamic()` imports for heavy components that aren't needed on initial load

- [ ] Use `<Suspense>` with fallbacks for slow-loading sections

- [ ] Run a Lighthouse audit (or [PageSpeed Insights](https://pagespeed.web.dev) and aim for 90+ on all scores

  

### Mobile

- [ ] Ensure your site is fully responsive

- [ ] Test with [Small SEO Tools Mobile-Friendly Test](https://smallseotools.com/mobile-friendly-test)

- [ ] Touch targets should be at least 44px

- [ ] Font size should not go below 16px (prevents iOS auto-zoom)

  

---

  

## 2. Content Strategy

  

### Before Writing

- [ ] Identify the **search intent** behind your target keyword (informational, navigational, commercial, transactional)

- [ ] Structure your content to match that intent

- [ ] Research keyword difficulty and search volume (Google Keyword Planner, AnswerThePublic)

  

### Writing & Structure

- [ ] Use a clear H1 that includes your target keyword

- [ ] Use H2/H3 headings to create a logical, scannable structure

- [ ] Include your target keyword naturally in the first 100 words

- [ ] Write concise FAQ sections with direct questions as headings (good for featured snippets)

- [ ] Link to credible external sources (e.g., scholarly, government, or authoritative sites) to build authority

- [ ] Add internal links to other relevant pages on your site

  

### Topic Clusters

- [ ] Plan a **pillar page** (broad, comprehensive guide) for each main topic

- [ ] Create **cluster pages** (subtopics) that link back to the pillar

- [ ] The pillar page should also link out to its cluster pages

  

### Content Accuracy

- [ ] Verify all facts, references, and citations before publishing

- [ ] If referencing religious texts, link to authoritative sources (e.g., sunnah.com)

- [ ] If scholars differ on a topic, represent both sides accurately, don't present one opinion as fact

- [ ] Add disclaimers where relevant (e.g., "our tool focuses on X, but Y also applies")

  

---

  

## 3. Analytics & Monitoring Setup

  

### Google Search Console

- [ ] Create an account and add your site as a property

- [ ] Verify ownership (HTML tag via `metadata` export is easiest in Next.js)

- [ ] Verify **both** www and non-www versions if both are live

- [ ] Submit your sitemap

- [ ] Enable email notifications for indexing and coverage issues

  

### Google Analytics 4

- [ ] Create a GA4 account, property, and web stream

- [ ] Add the gtag script to your `layout.tsx` using `next/script`

- [ ] Confirm data is flowing in the GA4 dashboard

  

### Ongoing Monitoring

- [ ] Check Search Console **Performance** tab regularly (clicks, impressions, CTR, position)

- [ ] Watch for **Coverage** issues (404s, crawl errors, indexing problems)

- [ ] Watch for **Core Web Vitals** failures in Search Console

- [ ] Configure `@vercel/speed-insights` to monitor Speed Insights on Vercel

- [ ] Run Lighthouse audits periodically to catch regressions

  

---

  

## 4. Pre-Launch Checklist

  

- [ ] All pages have unique titles and descriptions

- [ ] All images have `alt` text

- [ ] Schema markup is valid (test with Rich Results Test)

- [ ] Sitemap is submitted and Google can crawl it

- [ ] robots.txt is correctly blocking what should be blocked

- [ ] 301 redirect is working (not 307)

- [ ] Site passes Lighthouse with 90+ scores

- [ ] Site is mobile-friendly

- [ ] GA4 and Search Console are set up and verified

- [ ] Internal links between pages are working correctly

- [ ] No broken links

  

---

  

## 5. Quick Reference: What Goes Where

  


| What              | Where                                 |
|-------------------|---------------------------------------|
| robots.txt        | `public/robots.txt`                   |
| Sitemap           | `app/sitemap.ts`                      |
| Page metadata     | `metadata` export in each `page.tsx`  |
| Dynamic metadata  | `generateMetadata` in each `page.tsx` |
| Schema markup     | Inline JSON-LD in each `page.tsx`     |
| GA4 script        | `app/layout.tsx` via `next/script`    |
| Site verification | `metadata` export in root `layout.tsx |
| Fonts             | `app/layout.tsx` via `next/font`      |
