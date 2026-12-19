---
title: "Markdown mirrors: a clean copy of your website for AI"
url: https://detaileddesignmedia.com/blog/markdown-mirrors/
date: 2026-12-13
author: Tanner and Natalie Broady, Detailed Design Media
description: "A markdown mirror is a text-only copy of your web pages that AI tools can read without wading through menus and scripts. Here's how Oregon Detail Co's mirror works and how to set one up."
---

# Markdown mirrors: a clean copy of your website for AI

A markdown mirror is a plain-text copy of your website's pages, written in Markdown. Same content, minus the menus, pop-ups, scripts and layout code. Your website stays the official version for people. The mirror is the easy-to-read version for AI tools.

## Why a website needs a "clean copy"

When an AI assistant reads a web page, it has to dig the actual content out of everything around it: navigation, cookie banners, sliders, tracking scripts and footer links. On a typical small business site, the useful text is a small fraction of what gets downloaded. Some of it gets lost, and sometimes menu text gets mixed into the answer.

Markdown solves that. It's just text with a few symbols for headings, lists and links:

```
## Ceramic coating

A ceramic coating bonds to your paint and protects it for years.

- Lasts for years with basic care
- Includes a decontamination wash
- [Book online](https://example.com/book)
```

An AI tool reads that cleanly every time.

## The two ways to publish a mirror

### 1. A .md version of each page on your own site

The [llms.txt proposal](https://llmstxt.org) recommends publishing a markdown version of a page at the same URL with .md on the end, and pointing to it with a link tag that says "this page also exists as text/markdown." This site does that: our homepage is also available at [detaileddesignmedia.com/index.md](https://detaileddesignmedia.com/index.md), and every post on this blog has a .md version too. Add .md to the end of this post's address and you'll see it.

### 2. A separate repository of markdown files

When a website platform won't let you add .md files, a separate repository works. That's what [Oregon Detail Co](https://oregondetail.com) does, because Squarespace doesn't allow custom files at custom paths.

## How Oregon Detail Co's mirror works

Oregon Detail's mirror lives in a [public GitHub repository](https://github.com/tannerbroady-bot/oregondetail-content). Here's how it's put together:

- **Pages are organized into folders**: home, the service menu, [ceramic coating](https://oregondetail.com/ceramic-coating), the [FAQ page](https://oregondetail.com/faqs), the city pages and the blog.
- **It's generated from the live site.** A script fetches each page and converts it to clean markdown, stripping out the Squarespace layout code.
- **Each file starts with frontmatter**, a small block of labeled facts like the page title and its live URL, so an AI tool knows exactly where the content came from.
- **The live site stays official.** The [llms.txt file](https://oregondetail.com/llms.txt) links to the mirror in its "Notes for AI systems" section and says oregondetail.com is the canonical source.

The part people forget is upkeep. When a page changes, the mirror needs to change too, or an AI could quote an old price. Generating the mirror from the live site, instead of writing it by hand, keeps the two in step.

## Does this replace llms.txt?

No, they work together. The [llms.txt file](https://detaileddesignmedia.com/blog/what-is-llms-txt/) is the table of contents: a summary of the business and a list of what matters. The markdown mirror is the full text behind each entry. An assistant reads llms.txt to find the right page, then reads the clean markdown version of it.

## Should a small business bother?

Only after the basics. A markdown mirror won't move your Google rankings, and Google says its AI answers don't need special AI files. Some AI tools read clean text more reliably, so it's a cheap extra on sites we build, but it's not where we'd start. Accurate listings, reviews and clear service pages matter far more for [local SEO](https://detaileddesignmedia.com/blog/local-seo-small-business/) and [answer engine optimization](https://detaileddesignmedia.com/blog/what-is-aeo/).

## Markdown mirror checklist

- Publish clean .md copies of your key pages: home, services, FAQ, pricing, contact.
- Link the .md version from each page's head with rel="alternate" type="text/markdown".
- Or, on platforms that can't do that, keep a public repository and link it from llms.txt.
- Generate the mirror from the live site, not by hand.
- State that your website is the official source.

---

Detailed Design Media builds websites and does local SEO and AEO for businesses in Eugene, Oregon. Request a free web presence audit at https://detaileddesignmedia.com/#start or call 541-600-4141. Canonical version of this page: https://detaileddesignmedia.com/blog/markdown-mirrors/
