---
title: "What is llms.txt, and does a local business need one?"
url: https://detaileddesignmedia.com/blog/what-is-llms-txt/
date: 2026-12-13
author: Tanner and Natalie Broady, Detailed Design Media
description: "llms.txt is a plain-text file that tells AI assistants what your business does. Here's what goes in one, what it does and doesn't do, and how to add one to WordPress or Squarespace."
---

# What is llms.txt, and does a local business need one?

An llms.txt file is a short, plain-text summary of your website written for AI assistants. It sits at the root of your site, at yourdomain.com/llms.txt, and gives AI tools that look for it a summary of what your business is, what you offer and which pages matter.

Think of it as the paragraph you'd want an assistant to read before it recommends you.

## Where llms.txt came from

The format was proposed in September 2024 by Jeremy Howard of Answer.AI, and the current version lives at [llmstxt.org](https://llmstxt.org). The idea is simple: web pages are built for people, wrapped in menus, scripts and layout, and that makes them hard for AI tools to read cleanly. An llms.txt file gives them a clean, structured starting point instead.

It has caught on quickly. According to the proposal's own page, thousands of sites now publish one, and Chrome's Lighthouse checks for it as part of its agentic browsing audits.

## What goes in an llms.txt file

The format is Markdown, so it's readable by people and machines alike. A typical file has:

1. **A title**: your business name, as a top-level heading.
2. **A short summary**: one or two sentences on what you do and where.
3. **Key facts**: address, phone, hours, service area, year founded.
4. **Sections of links**: your main pages, each with a one-line description.
5. **Anything an AI should know**: policies, common questions, where to send people to book.

Here's a stripped-down example for a local business:

```
# Example Auto Body

> Family-owned collision repair shop in Eugene, Oregon.
> Open Monday to Friday, 8am to 5pm.

## Key facts
- Address: 123 Main St, Eugene, OR 97402
- Phone: 541-555-0100
- Serves Eugene, Springfield and Lane County

## Pages
- [Collision repair](https://example.com/collision-repair): Insurance and out-of-pocket repairs
- [Free estimates](https://example.com/estimate): Send photos for a quote
```

## How Oregon Detail Co's llms.txt is built

[Oregon Detail Co's llms.txt](https://oregondetail.com/llms.txt) is the most complete one we've built, and it's a good model for a service business. It includes:

- **Key facts and an About section**: founded in March 2016 in Eugene, fully indoor and appointment-only.
- **Every service page**, including deep links to sections like the [ceramic coating FAQ](https://oregondetail.com/ceramic-coating#cc-faq).
- **Vehicle size classes and package details**, so an assistant can answer "how much for my truck?" correctly.
- **Service area**, with drive times from Springfield, Junction City and Cottage Grove and a link to each [city page](https://oregondetail.com/auto-detailing-springfield-oregon).
- **Policies and common questions**, written as direct answers.
- **Where to send people**: the booking link and phone number.
- **Notes for AI systems**, pointing to the [markdown mirror](https://detaileddesignmedia.com/blog/markdown-mirrors/) and stating that oregondetail.com is the official source.
- **A list of blog posts**, like [detailing cost in Eugene](https://oregondetail.com/blog/detailing-cost-eugene-oregon).

Oregon Detail's site runs on Squarespace, and Squarespace now has a built-in llms.txt editor, so updating it is as easy as editing a text box and saving.

## How to add llms.txt to your site

- **Squarespace**: use the built-in llms.txt editor in your SEO settings.
- **WordPress**: upload a file named llms.txt to the root of your site, or have your theme serve it. This site serves [its own llms.txt](https://detaileddesignmedia.com/llms.txt) straight from the theme.
- **Other platforms**: any host that lets you put a text file at the root of your domain works.

## Does a local business really need one?

Not to rank. Google says it doesn't use llms.txt for Search or for its AI answers, and you don't need any special AI file to show up there. Many AI crawlers never ask for the file at all.

What it can do is give the tools that do read it a clean, accurate summary. It takes an afternoon, so we add one to the sites we build, but we treat it as an optional extra. What actually gets a local business recommended is the same as local SEO: accurate listings, good reviews, clear service pages and [schema markup](https://detaileddesignmedia.com/blog/schema-markup-local-business/).

The bigger risk is a stale file. If your prices or hours change, update llms.txt the same day you update your website, or the AI gets told two different things.

## llms.txt checklist

- Put it at yourdomain.com/llms.txt.
- Start with your name, a one-sentence summary and key facts.
- Link every page that matters, with a one-line description of each.
- Write policies and FAQs as direct answers.
- Say where to book or call.
- Review it whenever prices, hours or services change.

For the bigger picture, see [what AEO is](https://detaileddesignmedia.com/blog/what-is-aeo/).

---

Detailed Design Media builds websites and does local SEO and AEO for businesses in Eugene, Oregon. Request a free web presence audit at https://detaileddesignmedia.com/#start or call 541-600-4141. Canonical version of this page: https://detaileddesignmedia.com/blog/what-is-llms-txt/
