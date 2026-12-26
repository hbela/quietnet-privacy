---
title: QuietNet Privacy Policy
permalink: /
---

# QuietNet Privacy Policy

**Effective date:** December 25, 2026
**App:** QuietNet (Android, package `com.hajzerbela.quietnet`)
**Developer:** hbela
**Contact:** hajzerbela@gmail.com

QuietNet is a DNS firewall that runs on your device. It blocks connections to known malicious, tracking and telemetry domains by filtering DNS lookups locally. This policy explains what information QuietNet handles, where it goes, and the choices you have.

**In short:** QuietNet has no accounts, no analytics, no advertising, and no QuietNet server. Your DNS history, settings and statistics stay on your device. The only network traffic QuietNet itself creates is (1) forwarding the DNS lookups it does not block to a public DNS resolver and (2) downloading public blocklists.

For a plain-language walkthrough, with ways to check it yourself, see [How QuietNet works](https://hbela.github.io/quietnet-privacy/how-it-works/).

## 1. How QuietNet works

QuietNet uses Android's VPN feature (`VpnService`) to create a local, on-device VPN. Only DNS lookups (the step where an app asks "what is the address of example.com?") are routed through it. All other traffic, including the content of your web pages and apps, goes over your normal connection and is never seen, inspected or proxied by QuietNet.

For each DNS lookup, QuietNet checks the domain name against the blocklists and allow-list on your device:

- **Blocked domains** get an immediate "does not exist" answer from your own device. Nothing is sent over the network.
- **Allowed domains** are forwarded to a public DNS resolver (see section 3) and the answer is passed back to the requesting app.

## 2. Information stored on your device

QuietNet stores the following in its private app storage on your device. Other apps can't access it, and it's never uploaded by QuietNet.

| Data | Purpose | How long it is kept |
|---|---|---|
| Activity log: domain name, whether it was blocked or allowed, and the time | Shows your recent and most-blocked domains in the app | Deleted automatically after the period you choose in Settings (1, 7 or 30 days; default 7). You can limit it to blocked domains only, or clear it at any time. |
| Daily totals: number of lookups and number blocked per day | Dashboard and statistics | Until you clear the app's data or uninstall. These are counts only and contain no domain names. |
| Blocklists, your custom block rules and your allow-list | Deciding what to block | Until you change them, clear the app's data or uninstall. |
| Settings, e.g. log retention and whether protection should restart after reboot | Remembering your preferences | Until you clear the app's data or uninstall. |

To make statistics accurate even while the app is closed, the protection service briefly keeps recent decisions in a small on-device buffer (at most 5,000 entries) before the app moves them into the activity log, where your retention settings apply.

Uninstalling QuietNet, or using **Android Settings → Apps → QuietNet → Storage → Clear data**, deletes all of the above.

## 3. Information that leaves your device

QuietNet makes only these network connections:

**a) Forwarding allowed DNS lookups.** Domains that are not blocked are sent to Cloudflare's public DNS resolver (`1.1.1.1`) so the requesting app can connect. This is the same kind of lookup your phone would otherwise send to your mobile carrier's or Wi-Fi network's DNS resolver. Cloudflare receives the domain name being looked up and your device's public IP address. These lookups are sent over an encrypted connection (DNS-over-HTTPS, to `https://1.1.1.1/dns-query`, or `1.0.0.1` as a fallback), so your mobile carrier or Wi-Fi network can't read them. If the encrypted connection can't be made, the lookup fails; QuietNet never falls back to unencrypted DNS. Cloudflare's handling of this data is described in its resolver privacy policy: <https://developers.cloudflare.com/1.1.1.1/privacy/public-dns-resolver/>. QuietNet does not send Cloudflare anything beyond the DNS lookup itself.

**b) Downloading blocklists.** QuietNet downloads public blocklist files from GitHub: by default HaGeZi's Threat Intelligence list and, if your phone's maker has one, HaGeZi's telemetry list for that maker (`raw.githubusercontent.com`). Any optional lists you switch on are downloaded the same way, from the same host. This happens on first launch, when a list is more than 7 days old, or when you tap **Update**. To pick the right telemetry list, QuietNet reads your phone's manufacturer name on the device. It's never sent anywhere. These are ordinary file downloads. The host sees your IP address, as with any download, but QuietNet sends no personal data, identifiers or usage information.

QuietNet does **not**:

- send your DNS history, activity log, statistics, allow-list or settings to the developer or anyone else
- use analytics, crash-reporting, advertising or tracking SDKs
- require or support an account
- sell, rent or share personal information
- read the content of your traffic: no web pages, messages, passwords or app data

## 4. Permissions

| Permission | Why QuietNet needs it |
|---|---|
| VPN (`BIND_VPN_SERVICE`, granted through Android's VPN consent dialog) | To create the local, DNS-only VPN that performs filtering. Android shows a key icon whenever it is active. |
| Foreground service | To keep protection running, with a persistent notification so you always know it is on. |
| Notifications (Android 13+) | To show that persistent protection notification. |
| Run at startup (`RECEIVE_BOOT_COMPLETED`) | To restart protection after a reboot if you left it switched on. |
| Internet | To forward allowed DNS lookups and download blocklists. |

You can stop protection at any time from the app or the notification, or in **Android Settings → Network → VPN**, and you can revoke the VPN permission there.

## 5. Children

QuietNet is not directed at children under 13 and does not knowingly collect personal information from anyone.

## 6. Security

All data described in section 2 is kept in QuietNet's private app storage, which Android isolates from other apps. Because nothing is stored on a server, there is no server-side copy of your data that could be breached.

## 7. Your choices and rights

Because your data never leaves your device in identifiable form under the developer's control, you control it directly:

- choose how long the activity log is kept, limit it to blocked domains, or clear it (**Settings → Activity log**)
- switch individual blocklists on or off
- delete everything by clearing the app's data or uninstalling

The developer holds no personal data about you, so there's nothing for the developer to access, export or delete on request. If you have questions, contact hajzerbela@gmail.com.

## 8. Changes to this policy

If QuietNet's data handling changes, for example by adding a choice of encrypted DNS providers, this policy will be updated and the effective date above will change. Significant changes will also be noted in the app's release notes.

## 9. Contact

hbela
hajzerbela@gmail.com
