---
title: "Schema markup for local businesses, explained"
url: https://detaileddesignmedia.com/blog/schema-markup-local-business/
date: 2026-12-13
author: Tanner and Natalie Broady, Detailed Design Media
description: "What schema markup is, which types a local business should use, and a look at the structured data behind oregondetail.com."
---

# Schema markup for local businesses, explained

Schema markup is a block of code on your website that describes your business in a format search engines and AI tools read directly. Your visitors never see it. Google, Bing and AI assistants do.

Your homepage might say "Open weekdays 9 to 6" in big friendly type. Schema says the same thing in a strict format: open Monday, opens 09:00, closes 18:00. There's no guessing.

## Why it matters

Google says LocalBusiness structured data lets you tell it about things like your business hours and departments, and that it can feed the business details people see in Search and Maps ([Google Search Central](https://developers.google.com/search/docs/appearance/structured-data/local-business)).

AI assistants benefit the same way. When they assemble an answer about your business, structured data is one of the cleanest sources of facts they can find. It's a core part of [answer engine optimization](https://detaileddesignmedia.com/blog/what-is-aeo/).

## The schema types a local business should know

Schema uses a shared vocabulary from [schema.org](https://schema.org). These are the types that matter most for a local business:

- **LocalBusiness**, or better, a more specific subtype like AutoRepair, Restaurant or HomeAndConstructionBusiness. Google recommends using the most specific type that fits.
- **Organization**: your legal name, logo and social profiles.
- **WebSite**: your site name and URL.
- **Person**: the owner or founder, with credentials if you have them.
- **FAQPage**: the questions and answers on a FAQ page.
- **Service** and **Offer**: what you sell and the starting price.
- **BreadcrumbList**: where a page sits in your site.

## What's behind oregondetail.com

[Oregon Detail Co](https://oregondetail.com), our own detail shop, uses several of these together. Here's a simplified look at the main business block:

```
{
  "@context": "https://schema.org",
  "@type": "AutoWash",
  "name": "Oregon Detail Co",
  "legalName": "Oregon Detail Company LLC",
  "url": "https://oregondetail.com",
  "telephone": "+1-541-968-2804",
  "foundingDate": "2016-03",
  "address": {
    "@type": "PostalAddress",
    "streetAddress": "860 Conger St, Unit 14",
    "addressLocality": "Eugene",
    "addressRegion": "OR",
    "postalCode": "97402"
  },
  "areaServed": ["Eugene", "Springfield", "Cottage Grove", "Junction City"]
}
```

The real version goes further:

- **The most specific type available.** There's no "auto detailer" type in schema.org, so the site uses AutoWash, the closest automotive subtype, rather than plain LocalBusiness.
- **Hours as OpeningHoursSpecification**, so each day is stated exactly.
- **Geo coordinates and a map link**, which help with the "distance" part of local ranking.
- **A founder Person** with his International Detailing Association credential, linked through memberOf and hasCredential. That's a trust signal an AI can actually read.
- **sameAs links** to the business's official profiles, which tie the listings together.
- **A FAQPage** block for the questions on the [FAQ page](https://oregondetail.com/faqs).
- **A potentialAction** pointing to online booking.

The site is on Squarespace, which adds some schema of its own automatically. The detailed business schema is added through site-wide code injection in the header, so every page carries it.

## How to add schema to your site

- **WordPress**: a theme or plugin can output it. On custom themes, like the one this site runs on, we write it by hand in JSON-LD.
- **Squarespace**: paste JSON-LD into the site-wide header Code Injection.
- **Any site**: JSON-LD is a script tag in the page head. It doesn't touch your design.

Once it's live, run your page through Google's [Rich Results Test](https://search.google.com/test/rich-results) and the [Schema Markup Validator](https://validator.schema.org) to catch errors.

## Schema rules worth following

- **Only mark up what's on the page or true about the business.** Don't add reviews, prices or claims that aren't real.
- **Match your Google Business Profile exactly.** Same name, address, phone and hours. See [NAP consistency](https://detaileddesignmedia.com/blog/nap-consistency/).
- **Update it when things change.** Stale hours in schema are worse than none.
- **Don't mark up your own reviews as ratings** on your own site. Google doesn't show self-serving review stars for local businesses.

Schema pairs naturally with an [llms.txt file](https://detaileddesignmedia.com/blog/what-is-llms-txt/). Schema states the facts precisely; llms.txt explains them in plain language.

---

Detailed Design Media builds websites and does local SEO and AEO for businesses in Eugene, Oregon. Request a free web presence audit at https://detaileddesignmedia.com/#start or call 541-968-2804. Canonical version of this page: https://detaileddesignmedia.com/blog/schema-markup-local-business/
