---
title: "What website maintenance actually includes (and what happens without it)"
url: https://detaileddesignmedia.com/blog/website-maintenance-what-it-includes/
date: 2026-12-19
author: Tanner and Natalie Broady, Detailed Design Media
description: "Updates, backups, security, uptime, forms and the small fixes that keep a small business website working. What a website care plan should cover, and the problems that show up when nobody's looking after the site."
---

# What website maintenance actually includes (and what happens without it)

A website isn't finished at launch. Software gets updated, certificates expire, forms stop sending and phone layouts break, usually without anyone noticing until a customer mentions it. Website maintenance is the routine work that catches those problems before they cost you calls.

Here's what it should include, and what tends to go wrong without it.

## Software updates

Most small business sites run on WordPress or a similar system, with a theme and several plug-ins. Each one gets updates for security and compatibility.

- **What to do:** apply updates regularly, after a backup, and check the site afterward.
- **Without it:** out-of-date plug-ins are one of the most common ways small sites get hacked. Updating everything at once after a year of neglect is also when things break.

## Backups you can actually restore

- **What to do:** automatic backups, stored somewhere other than the website's own server, kept for several weeks. Test a restore now and then.
- **Without it:** a bad update, a hack or a host problem can take the whole site with it. A backup that was never tested may not restore when you need it.

## Security and HTTPS

- **What to do:** keep the SSL certificate renewing automatically, use strong logins with two-factor sign-in where possible, and remove old user accounts.
- **Without it:** browsers show a "Not secure" warning when a certificate lapses, and many visitors leave on the spot.

We found two client sites in 2026 whose certificates were being renewed by hand. We set both to renew automatically on the server, so nobody has to remember.

## The "unstyled on phones" problem

One problem we check for on every site: a page that loads without its design, as plain black text on white, usually on phones. The cause is often mixed content. The page itself loads over https, but its stylesheet or images are requested over plain http, and the phone's browser blocks them. A page cache can make it worse by saving a copy built over http and serving it to everyone.

- **What to do:** force http to https at the server, make sure every stylesheet, script and image loads over https, and stop the cache from saving http copies.
- **Without it:** some visitors see a broken site while it looks fine on your own computer.

We ran into this on a client's site in December 2026: on phones, the homepage sometimes loaded as plain text, while it looked fine on a desktop. The page cache had saved a copy built over http and was handing it to visitors. Since then we run a mixed content check on every site we build or launch.

## Uptime and speed

- **What to do:** monitor the site so someone is alerted when it goes down, and check mobile speed every few months.
- **Without it:** a site can be down for a weekend before anyone notices. Speed tends to slip as photos and plug-ins pile up.

## Forms and email delivery

- **What to do:** send a test through every contact, quote and booking form regularly, and check that the emails arrive. Keep a copy of each submission saved on the site as well.
- **Without it:** forms fail silently. The visitor sees "thanks," and the request never reaches you.

## Domain and hosting renewals

- **What to do:** keep the domain in your own name, on auto-renew, with a payment method that won't expire.
- **Without it:** an expired domain takes down your website and email at once, and getting it back can be slow or impossible.

## Keeping the content true

- **What to do:** update hours, prices, services, staff and photos when they change, and keep your [name, address and phone consistent](https://detaileddesignmedia.com/blog/nap-consistency/) everywhere.
- **Without it:** old hours and prices on your site get repeated by Google and AI assistants, and customers show up when you're closed.

## Watching Google's reports

- **What to do:** check [Google Search Console](https://detaileddesignmedia.com/blog/google-search-console-guide/) for pages Google can't index, security issues and broken links.
- **Without it:** problems that quietly remove pages from Google can go unnoticed for months.

## Do it yourself or hand it off

All of this can be done in house if someone has the time and keeps to a schedule. Ask whoever maintains your site [the right questions](https://detaileddesignmedia.com/blog/questions-to-ask-a-web-designer/): who has the backups, who owns the domain and how you'd know if a form stopped working.

Our [website care plans](https://detaileddesignmedia.com/website-care-plans/) cover hosting, SSL, backups, updates, uptime monitoring and an hour of edits each month, month to month. If you're not sure what shape your site is in, a [free web presence audit](https://detaileddesignmedia.com/#audit) is a good place to start.

---

Detailed Design Media builds websites and does local SEO and AEO for businesses in Eugene, Oregon. Request a free web presence audit at https://detaileddesignmedia.com/#start or call 541-600-4141. Canonical version of this page: https://detaileddesignmedia.com/blog/website-maintenance-what-it-includes/
