---
layout: page
title: Wicked P.I. - Privacy Policy
permalink: /pebcak-consulting-llc/wickedpi/privacy/
---

# Wicked P.I.: Privacy Policy

**Effective Date:** November 1, 2026  
**Last Updated:** December 2, 2026  
**Application:** Wicked P.I. (`com.pebcakconsulting.wickedpi`, iOS, iPadOS, Android)  
**Publisher:** PEBCAK Consulting LLC  
**Developer Contact:** [support@pebcakconsulting.com](mailto:support@pebcakconsulting.com) | [sonofagl1tch@pebcakconsulting.com](mailto:sonofagl1tch@pebcakconsulting.com)  

---

## 1. Executive Summary

PEBCAK Consulting LLC ("we", "us", or "our") designs **Wicked P.I.** around local-first mystery gameplay and clear user privacy controls:

- **Zero Custom Servers & Zero Personal Accounts:** We operate zero custom backend servers and do not collect, request, store, or transmit names, email addresses, phone numbers, photos, contacts, microphone audio, camera input, or precise geographic location.
- **Preset Callsigns Only:** Players never enter free-form names, emails, or passwords. Detective callsigns are selected from pre-approved preset titles, with zero social chat or user-generated content.
- **No iOS Cross-App Tracking (`NSPrivacyTracking = false`):** On iOS and iPadOS, the Apple Identifier for Advertisers (`IDFA`) is never requested or accessed.
- **Transparent Ad Consent (Google UMP):** On the free tier, optional advertisements are served by Google AdMob after gathering consent via the Google User Messaging Platform (**UMP**) SDK where required, with an in-app **Ad Privacy Choices** option in Precinct HQ and Store settings.

---

## 2. Information We Process and Store

### A. Local Game Progression & Optional Platform Cloud Sync
- **Data Stored:** Solved case stars, detective rank, unlocked wardrobe outfits, Precinct 13 furnishings, sticker album completion, coin balance, and audio or caption settings.
- **Storage Location:** Sandboxed within your device's local application container (protected by HMAC-SHA256 integrity verification via Apple Keychain or Android Keystore) and optionally synced through your personal **Apple iCloud Key-Value Store / Game Center** (iOS/iPadOS) or **Google Play Games Services / Android Auto Backup** (Android) under Apple's and Google's respective privacy policies. PEBCAK Consulting LLC cannot view or access your save files.

### B. Advertising, UMP Consent & Ad-Free Controls (Free Tier Only)
- **Partner:** Google AdMob (Google Mobile Ads SDK) with Google User Messaging Platform (**UMP**) consent management.
- **Delayed Initialization:** Measurement and SDK startup remain paused (`GADDelayAppMeasurementInit = true` on iOS; `DELAY_APP_MEASUREMENT_INIT = true` on Android) until UMP consent flow completion on the free tier, and remain disabled when an active ad-free pass or lifetime unlock is present.
- **Data Handled by AdMob (Free Tier Only):** When ads are active on the free tier, the Google Mobile Ads SDK may collect and process your Google Advertising ID (`AD_ID` on Android; contextual non-tracking ads with `NSPrivacyTracking = false` on iOS/iPadOS), coarse IP-derived location, ad-interaction events (impressions and clicks), and SDK diagnostics for ad delivery, measurement, and fraud prevention, subject to your UMP consent choices in the EEA, UK, Switzerland, and applicable US states.
- **Partner Disclosures:** See [How Google uses information from sites or apps that use our services](https://policies.google.com/technologies/partner-sites){:rel="noopener noreferrer"} and the [Google Privacy Policy](https://policies.google.com/privacy){:rel="noopener noreferrer"}.
- **User Controls & Permanent Ad Removal:**
  - Open **HQ -> Menu -> Ad Privacy Choices** (or inside the Ad-Free Store overlay) when applicable in your region to review or update your UMP consent preferences at any time.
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
