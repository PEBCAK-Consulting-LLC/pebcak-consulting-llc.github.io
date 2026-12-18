---
layout: page
title: Wicked P.I. - Privacy Policy
permalink: /pebcak-consulting-llc/wickedpi/privacy/
---

# Wicked P.I.: Privacy Policy

**Effective Date:** November 1, 2026  
**Last Updated:** December 17, 2026  
**Application:** Wicked P.I. (`com.pebcakconsulting.wickedpi`, iOS, iPadOS, Android)  
**Publisher:** PEBCAK Consulting LLC  
**Developer Contact:** [support@pebcakconsulting.com](mailto:support@pebcakconsulting.com) | [sonofagl1tch@pebcakconsulting.com](mailto:sonofagl1tch@pebcakconsulting.com)  

---

## 1. Executive Summary

PEBCAK Consulting LLC ("we", "us", or "our") designs **Wicked P.I.** around local-first mystery gameplay and clear user privacy controls:

- **Zero Custom Servers & Zero Personal Accounts:** We operate zero custom backend servers and do not collect, request, store, or transmit names, email addresses, phone numbers, photos, contacts, microphone audio, camera input, or precise geographic location.
- **Preset Callsigns Only:** Players never enter free-form names, emails, or passwords. Detective callsigns are selected from pre-approved preset titles, with zero social chat or user-generated content.
- **No iOS Cross-App Tracking (`NSPrivacyTracking = false`):** On iOS and iPadOS, the Apple Identifier for Advertisers (`IDFA`) is never requested or accessed.
- **Transparent Ad Privacy Controls:** On the free tier, `v5.0.0+` builds serve optional advertisements through **Unity LevelPlay** (Unity Ads primary, with a dormant Google AdMob mediated adapter kept disabled until activated in mediation), and earlier builds (`v4.5.2` and prior) use Google AdMob with Google User Messaging Platform (**UMP**). An in-app **Ad Privacy Choices** option is provided in Precinct HQ and Store settings.

---

## 2. Information We Process and Store

### A. Local Game Progression & Optional Platform Cloud Sync
- **Data Stored:** Solved case stars, detective rank, unlocked wardrobe outfits, Precinct 13 furnishings, sticker album completion, coin balance, and audio or caption settings.
- **Storage Location:** Sandboxed within your device's local application container (protected by HMAC-SHA256 integrity verification via Apple Keychain or Android Keystore) and optionally synced through your personal **Apple iCloud Key-Value Store / Game Center** (iOS/iPadOS) or **Google Play Games Services / Android Auto Backup** (Android) under Apple's and Google's respective privacy policies. PEBCAK Consulting LLC cannot view or access your save files.

### B. Advertising, Privacy Consent & Ad-Free Controls (Free Tier Only)
- **Partners:** **Unity LevelPlay (Unity Technologies: Unity Ads and ironSource Ads)** on `v5.0.0+` builds, alongside a dormant **Google AdMob** mediated adapter bundled solely as an optional future fallback (disabled in mediation unless activated). Earlier builds (`v4.5.2` and prior) use **Google AdMob (Google Mobile Ads SDK)** with Google User Messaging Platform (**UMP**) consent management.
- **Delayed Initialization:** Measurement flags remain paused at launch (`GADDelayAppMeasurementInit = true` on iOS; `DELAY_APP_MEASUREMENT_INIT = true` on Android). On `v5.0.0+`, `LevelPlay.init` runs only after the first frame on the free tier with default-safe privacy flags applied first (GDPR personalized-ad consent off by default, CCPA/US state opt-out supported), and third-party ad SDK initialization is skipped whenever an active ad-free pass or lifetime unlock is present. On earlier AdMob builds, startup waits for UMP consent gathering.
- **Data Handled by Ad Partners (Free Tier Only):** When ads are active on the free tier, the active advertising SDK (Unity LevelPlay / Unity Ads / ironSource Ads, and Google Mobile Ads if active as fallback or on earlier builds) may collect and share your Android Advertising ID (`AD_ID` on Android; contextual non-tracking ads with `NSPrivacyTracking = false` on iOS/iPadOS), device and user identifiers, coarse IP-derived location, ad-interaction events and app-usage times (impressions, clicks, and retention signals), installed app-store package checks on Android (used by Unity Ads for app functionality, ad delivery, attribution, analytics, and fraud prevention), in-app purchase history signals (via Google Play Billing / StoreKit transaction telemetry for analytics and ad measurement), and SDK diagnostics and crash logs for app functionality, ad delivery, analytics, and fraud prevention, subject to your consent choices.
- **Partner Disclosures:** See the [Unity Game Player and App User Privacy Policy](https://unity.com/legal/game-player-and-app-user-privacy-policy){:rel="noopener noreferrer"}, [How Google uses information from sites or apps that use our services](https://policies.google.com/technologies/partner-sites){:rel="noopener noreferrer"}, and the [Google Privacy Policy](https://policies.google.com/privacy){:rel="noopener noreferrer"}.
- **User Controls & Permanent Ad Removal:**
  - Open **HQ -> Menu -> Ad Privacy Choices** (or inside the Ad-Free Store overlay) to review or update your ad privacy and consent preferences (GDPR personalized ads and US state CCPA do-not-sell/share toggles on `v5.0.0+`, or Google UMP on earlier builds where applicable) at any time.
  - Reset or delete your Advertising ID in **Android Settings -> Security & privacy -> Privacy -> Ads**.
  - Toggle off optional rewarded video boosts inside the **Settings / Store** panel, or remove all ads permanently via the **Lifetime Ad-Free Unlock** (`com.pebcakconsulting.wickedpi.adfreelifetime`) or **Master Detective VIP Pass**.

### C. In-App Purchases
- **Platform Billing:** Processed exclusively by Apple App Store (**StoreKit**) or **Google Play Billing**.
- **Verification Gate:** Purchase buttons, external links, and **Restore Purchases** actions are shielded behind an adult math verification challenge and hold confirmation to prevent accidental taps.
- **Purchase Data:** PEBCAK Consulting LLC never receives or stores payment credentials, credit card numbers, or billing addresses.

---

## 3. Children's Privacy & Data Deletion

- **General Audience Policy:** Wicked P.I. is a general-audience mystery adventure (`13+` on Google Play) and is not directed to children under 13 (or under 16 in applicable jurisdictions). We do not knowingly collect personal information from children. If you believe a child has sent personal information via an email support inquiry, please contact us at [support@pebcakconsulting.com](mailto:support@pebcakconsulting.com) and we will promptly delete that correspondence.
- **Erase Data:** Delete the application from your device or clear app storage in system settings to remove all local progress immediately, and manage cloud save data directly in your Apple iCloud or Google Play Games settings.

---

## 4. Contact Information

If you have questions or concerns regarding our privacy practices, please contact:

**PEBCAK Consulting LLC**  
Email: [support@pebcakconsulting.com](mailto:support@pebcakconsulting.com) | [sonofagl1tch@pebcakconsulting.com](mailto:sonofagl1tch@pebcakconsulting.com)  
Website: [https://pebcak-consulting-llc.github.io](https://pebcak-consulting-llc.github.io)

---

[Back to Home]({{ "/" | relative_url }}) &bull; [Wicked P.I. Overview]({{ "/wickedpi/" | relative_url }}) &bull; [Support]({{ "/wickedpi/support/" | relative_url }}) &bull; [Terms of Service]({{ "/wickedpi/terms/" | relative_url }})
