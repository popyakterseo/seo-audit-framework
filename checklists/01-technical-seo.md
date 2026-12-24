# 01. Technical SEO Checklist

Mark each item: Pass / Fail / N/A

## Crawling and indexing
- [ ] robots.txt exists and does not block important pages
- [ ] XML sitemap exists, is submitted in Search Console and only lists 200 status, indexable URLs
- [ ] No important pages set to noindex by mistake
- [ ] Indexed page count in Search Console roughly matches the real page count
- [ ] No large number of "Crawled, currently not indexed" pages
- [ ] Staging or dev sites are blocked from indexing

## Site architecture
- [ ] Every important page is reachable within 3 clicks of the homepage
- [ ] No orphan pages (pages with zero internal links)
- [ ] Clean, readable URLs (lowercase, hyphens, no random parameters)
- [ ] Breadcrumbs on deeper pages

## Status codes and redirects
- [ ] No internal links pointing to 404 pages
- [ ] No redirect chains (more than 1 hop)
- [ ] Old URLs from previous site versions redirect with 301s
- [ ] HTTP redirects to HTTPS, and www and non-www resolve to one version

## Duplicate content
- [ ] Every page has a self-referencing canonical tag
- [ ] No duplicate title tags or meta descriptions across pages
- [ ] Parameter and filter URLs are canonicalised or blocked

## Speed and Core Web Vitals
- [ ] LCP under 2.5s on mobile
- [ ] INP under 200ms
- [ ] CLS under 0.1
- [ ] Images compressed and served in WebP or AVIF
- [ ] Images lazy loaded below the fold

## Mobile
- [ ] Site is fully responsive
- [ ] Tap targets are big enough and text is readable without zooming
- [ ] Phone number is a clickable tel: link

## Structured data
- [ ] LocalBusiness (or the right subtype) schema on the homepage and contact page
- [ ] Service schema on service pages where relevant
- [ ] FAQ, Review and Breadcrumb schema where relevant
- [ ] No errors in the Rich Results Test

## Security
- [ ] Valid SSL certificate
- [ ] No mixed content warnings
- [ ] No security issues reported in Search Console
