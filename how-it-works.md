---
title: How QuietNet works
permalink: /how-it-works/
---

# How QuietNet works

QuietNet is a DNS firewall that runs on your phone. This page explains exactly what it does with your traffic, what it stores, what leaves your phone, and how you can check all of it yourself. For the formal version, see the [privacy policy](https://hbela.github.io/quietnet-privacy/).

## The short version

- QuietNet only sees **domain names**, such as `example.com`. It never sees the pages, messages, passwords or files that apps send.
- **Blocked** lookups are answered on your phone. Nothing goes over the network.
- **Allowed** lookups go to Cloudflare's DNS service, **encrypted**, so your Wi-Fi or mobile network can't read them.
- Your activity log stays **on your phone**. It's deleted automatically after 7 days by default, and it isn't included in backups.
- There's no account, no analytics, no ads and no QuietNet server. The developer receives **nothing**.

## What happens when an app connects somewhere

Before an app can connect to a website or service, it asks: "What's the address of `tracker.example.com`?" That question is a **DNS lookup**.

1. QuietNet uses Android's VPN feature to receive **only DNS lookups**. The VPN routes a single virtual address (`10.10.10.1`) to the app. All other traffic, including your web pages, videos and app data, uses your normal connection and never passes through QuietNet.
2. QuietNet checks the domain against the blocklists and your own rules, all stored on your phone.
3. **If it's on a list,** QuietNet answers "this domain doesn't exist" straight away. The app can't connect, and nothing is sent anywhere.
4. **If it isn't on a list,** QuietNet sends the lookup to Cloudflare (`1.1.1.1`) over **DNS-over-HTTPS**, the same encryption that protects websites, and passes the answer back to the app.
5. If the encrypted connection fails, the lookup fails. QuietNet **never falls back to unencrypted DNS.**

## What leaves your phone

QuietNet makes exactly two kinds of network connections:

| Connection | What's sent | Who receives it |
|---|---|---|
| Allowed DNS lookups | The domain name, encrypted | Cloudflare's public DNS. Without QuietNet, your carrier or Wi-Fi network would get these lookups, unencrypted. Cloudflare's [resolver privacy policy](https://developers.cloudflare.com/1.1.1.1/privacy/public-dns-resolver/) covers what it keeps. |
| Blocklist downloads | An ordinary file request, with no identifiers or usage data | GitHub (`raw.githubusercontent.com`), which hosts the public [HaGeZi blocklists](https://github.com/hagezi/dns-blocklists). Lists are downloaded on first launch, when they're more than 7 days old, or when you tap Update. |

Like any internet connection, both reveal your phone's public IP address to the server you connect to. QuietNet is a filter, not an anonymity tool.

## What stays on your phone

| Data | Kept for |
|---|---|
| Activity log: domain, blocked or allowed, and the time | 1, 7 or 30 days (your choice; 7 by default). You can log blocked domains only, or clear the log at any time. |
| Daily totals: number of lookups and number blocked | Until you clear the app's data. These are numbers only, with no domain names. |
| Blocklists, your block rules and your allow-list | Until you change them |
| Settings | Until you change them |

All of this is in QuietNet's private storage, which other apps can't read. **Android backup is turned off** for QuietNet, so none of it is copied to Google Drive or a new phone. Uninstalling the app, or **Settings → Apps → QuietNet → Storage → Clear data**, deletes everything.

## What QuietNet doesn't do

- No account, sign-in or email address
- No analytics, crash reporting, advertising or tracking code
- No server: there's nowhere for your data to be uploaded, sold or leaked from
- No reading of your traffic: it never sees page content, messages, passwords or app data
- No selling or sharing of anything, because it never collects anything

## Check it yourself

You don't have to take our word for any of this:

- **The key icon.** Android shows a key icon in the status bar whenever a VPN is active, and QuietNet also shows a persistent notification. If you don't see them, QuietNet isn't running.
- **See a block happen.** With protection on, open `google-analytics.com` or `mixpanel.com` in a browser. The page won't load, and the domain appears as **BLOCK** on the Dashboard. Ordinary sites load normally and appear as **ALLOW**.
- **Data usage.** In **Settings → Apps → QuietNet → Mobile data**, QuietNet's usage stays tiny: DNS lookups and the occasional list download. If it were carrying your traffic, the number would be large.
- **The VPN connection.** In **Settings → Network → VPN**, you can see QuietNet, disconnect it or revoke its permission at any time.

## Honest limitations

- **It blocks domains, not content.** If ads or tracking come from the same domain as the content you want (for example, some video sites), DNS filtering can't separate them.
- **Some lookups can bypass it.** If Android's **Private DNS** is set to a specific provider, or a browser uses its own secure DNS (for example, Chrome's "Use secure DNS"), those lookups don't go through QuietNet. Set Private DNS to Off or Automatic. The in-app Guide shows how.
- **Only one VPN at a time.** Android allows one active VPN, so QuietNet can't run alongside another VPN app.
- **Wi-Fi sign-in pages.** Some hotel or airport Wi-Fi sign-in pages won't load while protection is on. Stop protection, sign in, then start it again.
- **It doesn't hide your IP address.** QuietNet isn't an anonymity VPN.

## Questions

Write to hajzerbela@gmail.com. The developer is happy to explain any detail of how QuietNet handles your data.
