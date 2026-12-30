---
slug: fixing-www-redirects-for-cloudflare-workers-custom-domains
title: Fixing www Redirects for Cloudflare Workers Custom Domains
description: Learn why www.example.com returned a 522 error on Cloudflare Workers and how to add a proxied DNS record, create a redirect rule, and enable HTTPS for seamless 301 redirects.
author: Vijay Thirugnanam
coverImage: ""
type: ex
createdTime: 2026-11-10T03:35:16.181Z
updatedTime: 2026-11-10T03:35:16.181Z
chatId: f6c23acb-634e-4894-b01a-6267b58ba87f
redirects: []
---
I deployed a static site to Cloudflare Workers and attached the custom domain `exactyes.com`. That worked straight away. `www.exactyes.com` didn't. Here's what went wrong and how I fixed it.

## The goal

There should be one canonical URL. Visitors who type `www.exactyes.com` should get a permanent (301) redirect to `https://exactyes.com`, keeping any path and query string.

## Step 1: Add a proxied DNS record for `www`

A redirect rule only runs on traffic that passes through Cloudflare's proxy, so `www` needs a DNS record even though nothing will be served from it.

In **DNS → Records**, add:

| Type | Name | IPv4 address | Proxy status |
|------|------|--------------|--------------|
| A    | www  | 192.0.2.1    | Proxied (orange cloud) |

`192.0.2.1` is a reserved documentation address. It's only a placeholder, because Cloudflare answers the request before it would ever reach that address.

## Step 2: Add the redirect rule (the step I forgot)

With only the DNS record in place, `www` didn't work. `curl` explained why:

```
$ curl -I https://www.exactyes.com
HTTP/2 522
server: cloudflare
```

A **522** means Cloudflare tried to connect to the origin and timed out. With no redirect rule, Cloudflare sent the request on to the placeholder `192.0.2.1`, where nothing is listening.

The fix is in **Rules → Redirect Rules → Create from template → "Redirect from WWW to root"**:

- **Request URL:** `https://www.*`
- **Target URL:** `https://${1}`
- **Status:** 301
- **Preserve query string:** on

Deploy it, then check:

```
$ curl -I "https://www.exactyes.com/test?x=1"
HTTP/2 301
location: https://exactyes.com/test?x=1
```

## Step 3: Cover plain `http://`

The template only matches `https://` requests, so `http://www.exactyes.com` still timed out. Turn on **SSL/TLS → Edge Certificates → Always Use HTTPS**. Cloudflare then upgrades every http request to https first, and the redirect rule handles the rest.

## Gotcha: your own machine's DNS cache

When I first tested, my browser and `curl` said the host couldn't be found, even though public resolvers (1.1.1.1, 8.8.8.8) already returned the new record. macOS had cached an earlier "does not exist" answer, which can last up to the zone's negative-cache TTL (30 minutes here). To clear it:

```
sudo dscacheutil -flushcache; sudo killall -HUP mDNSResponder
```

## Checklist for each domain

1. Worker custom domain on the apex (`example.com`)
2. Proxied `A www 192.0.2.1` record
3. Redirect rule: `https://www.*` → `https://${1}` (301, keep the query string)
4. Always Use HTTPS on
5. Test: `curl -I https://www.example.com` should return a `301`, not a `522`

If you manage many domains, **Bulk Redirects** at the account level lets you keep all the `www → apex` mappings in one list instead of one rule per domain. Each domain still needs its proxied `www` record.
