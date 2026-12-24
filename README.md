# SEO Audit Framework

A practical, repeatable system for auditing local service business websites. Built from real agency work across roofing, HVAC, plumbing, auto body, accountancy, therapy and retail clients in Canada and the UK.

## Why this exists

Most SEO audits are either too generic or too long for a client to act on. This framework keeps every audit:

- **Consistent** : same checks, same scoring, every site
- **Prioritised** : every issue gets an impact and effort score
- **Client ready** : the report template turns findings into a clear action plan

## Structure

```
seo-audit-framework/
├── checklists/
│   ├── 01-technical-seo.md
│   ├── 02-on-page-seo.md
│   ├── 03-local-seo.md
│   ├── 04-link-building.md
│   └── 05-cro.md
└── templates/
    ├── audit-scoring.csv
    ├── link-prospects.csv
    └── audit-report-template.md
```

## How to use it

1. **Crawl the site** with Screaming Frog, Sitebulb or a similar tool.
2. **Work through each checklist** in order and mark every item Pass, Fail or N/A.
3. **Log every Fail** in `templates/audit-scoring.csv` with an Impact (1 to 5) and Effort (1 to 5) score.
4. **Sort by Priority** (Impact x (6 minus Effort)). Highest numbers are your quick wins.
5. **Write the report** using `templates/audit-report-template.md`.

## Priority scoring

| Impact | Effort | Priority | Meaning |
|---|---|---|---|
| 5 | 1 | 25 | Do this week |
| 4 | 2 | 16 | Do this month |
| 3 | 3 | 9 | Plan it |
| 2 | 5 | 2 | Backlog |

## Tools I use

Google Search Console, Google Analytics 4, Screaming Frog, PageSpeed Insights, Ahrefs or Semrush, Google Business Profile, Rich Results Test.

## Author

**Popy Akter**, SEO Manager. Portfolio: https://popyakterseo.github.io/

## License

MIT. Free to use and adapt.
