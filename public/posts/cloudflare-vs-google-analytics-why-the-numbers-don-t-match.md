---
slug: cloudflare-vs-google-analytics-why-the-numbers-don-t-match
title: "Cloudflare vs. Google Analytics: Why the Numbers Don't Match"
description: Confused by mismatched data? Learn why Cloudflare and Google Analytics numbers differ, including bot traffic and how to fix the 'DNS Only' setting.
author: Vijay Thirugnanam
coverImage: ""
type: ex
createdTime: 2026-05-23T13:32:05.978Z
updatedTime: 2026-05-23T13:32:05.978Z
chatId: 009cd32f-cc99-4637-bf31-bcde11bfc749
redirects:
  - 009cd32f-cc99-4637-bf31-bcde11bfc749
  - why-google-analytics-reports-higher-traffic-than-cloudflare
---
It is incredibly frustrating for website owners to look at their dashboard and see two completely different numbers for the same traffic. One of the most common sources of confusion is the discrepancy between Cloudflare Analytics and Google Analytics (GA).

Usually, server-side analytics (like Cloudflare) report higher numbers than client-side analytics (like GA). But sometimes, the tables turn, and Google reports *more* traffic than Cloudflare.

If you are seeing mismatched data, here is why it happens and, specifically, why your setup might be causing Google to report higher numbers.

## The Basics: How They Track

Before diving into the specific mismatch, it is important to understand the fundamental difference in how these two tools count a visitor.

*   **Cloudflare (Server-Side):** Cloudflare sits in front of your website. It counts every request that hits its network before reaching your server. It counts the traffic regardless of what browser the user is using or what scripts are blocked.
*   **Google Analytics (Client-Side):** Google relies on a piece of JavaScript code placed on your website. For a user to be counted, their browser must load the page, read the code, and successfully send a signal back to Google’s servers.

Because of this difference, Cloudflare usually reports higher numbers. This is because Cloudflare counts bots, ad blockers (usually), and every single file request, while Google only counts users who successfully execute the tracking script.

## Scenario 1: Why Cloudflare is Usually Higher

If your Cloudflare numbers are significantly higher than Google’s, it is typically due to one of three factors:

1.  **Ad Blockers:** Many users install extensions that block `google-analytics.com`. Cloudflare sees the user arrive, but Google’s script is never allowed to fire.
2.  **Bots and Crawlers:** Search engine bots (like Googlebot) and spam bots browse your site constantly. They make HTTP requests (which Cloudflare counts) but they do not execute JavaScript (so Google ignores them).
3.  **JavaScript Errors:** If a user has a slow connection or a script crashes on your site, the page might load partially, but the Google Analytics code might never run.

## Scenario 2: Why Google Might Be Higher

It is less common, but many admins find that Google Analytics reports *more* traffic than Cloudflare. If this is happening to you, it is usually due to "Ghost Traffic," Single Page Applications, or a specific DNS configuration error.

### The "Ghost" Referral Spam
This is a very common cause for inflated Google Analytics numbers. Spammers and bots don’t actually visit your website. Instead, they ping Google’s servers directly using your tracking ID.

*   **What happens:** They send fake data to Google pretending to visit your site.
*   **The Result:** Google Analytics counts these as "sessions." Because these bots never touched your server, Cloudflare saw nothing and reports zero traffic for these hits.

### Single Page Applications (SPAs)
If your site is built using React, Vue, or Angular, you may be using "Virtual Pageviews."
*   **The Flow:** A user loads your site once. As they click links to navigate, the site changes the content without refreshing the page.
*   **Google:** You configure GA to fire every time the content changes. One user could trigger 15 hits.
*   **Cloudflare:** Cloudflare only sees the initial request. It has no idea the user is navigating within the page.

## The "Smoking Gun": The DNS Only (Grey Cloud) Issue

If your Google Analytics numbers are higher than Cloudflare’s, there is one very specific configuration issue that is likely the cause: **Your A record is set to "DNS Only."**

In Cloudflare, records can be "Proxied" (Orange Cloud) or "DNS Only" (Grey Cloud).

### What DNS Only Means
When an A record is set to DNS Only, Cloudflare acts strictly as a phonebook. It tells the visitor where your website is hosted, but it does not intercept the traffic.

*   **The Traffic Flow:** User Browser -> (Asks Cloudflare for IP) -> Cloudflare provides IP -> User Browser -> **Goes directly to your hosting server.**

Because the traffic bypasses Cloudflare’s proxy network, two things happen:

1.  **Cloudflare Analytics becomes blind:** The requests go straight to your host. Cloudflare cannot log the HTTP requests because it never handled them.
2.  **Google Analytics works normally:** Since the visitor successfully reaches your server and loads the page, the Google Analytics script fires perfectly.

### The Apples-to-Oranges Comparison
When your record is DNS Only, you are likely comparing two completely different metrics:

*   **Google Analytics:** Is counting **Pageviews**. If a visitor looks at 5 different pages on your site, Google logs 5 hits.
*   **Cloudflare:** Is counting **DNS Queries**. A browser asks Cloudflare "Where is this site?" once, and then caches that answer for hours.

### The Result
A single user could trigger 10 pageviews (Logged by Google) while only triggering 1 DNS query (Logged by Cloudflare). In this scenario, Google Analytics will almost always appear to have massive amounts of traffic compared to Cloudflare.

## How to Fix It

If you want Cloudflare to provide accurate analytics that match your traffic volume, you need to ensure the traffic is actually flowing through Cloudflare.

1.  Log in to the Cloudflare Dashboard.
2.  Go to **DNS** > **Records**.
3.  Find your main A record or CNAME record (usually `@` or `www`).
4.  Click the **Grey Cloud** icon until it turns **Orange**.

By switching to the "Orange Cloud" (Proxied) status, you force all traffic through Cloudflare’s network. This allows Cloudflare to see the HTTP requests, count the pageviews, and provide analytics that accurately reflect your server traffic.

Once this is done, you may see Cloudflare's numbers rise to match or exceed Google's, which is the expected healthy relationship between server-side and client-side analytics.