---
layout: page
title: Radical Rush - Privacy Policy
permalink: /pebcak-consulting-llc/radical-rush/privacy/
---

# Radical Rush: Privacy Policy

**Effective Date:** November 18, 2026  
**Last Updated:** December 2, 2026  
**Application:** Radical Rush / Radical Rush 90s (`com.pebcakconsulting.radicalrush`, iOS, iPadOS, Android)  
**Publisher:** PEBCAK Consulting LLC  
**Developer Contact:** [support@pebcakconsulting.com](mailto:support@pebcakconsulting.com) | [sonofagl1tch@pebcakconsulting.com](mailto:sonofagl1tch@pebcakconsulting.com)  

---

## 1. Executive Summary

PEBCAK Consulting LLC ("we", "us", or "our") builds **Radical Rush** with local-first gameplay and clear privacy controls:

- **Zero Custom Servers & Zero Personal Accounts:** We operate zero custom backend servers and never request, collect, store, or transmit names, email addresses, phone numbers, photos, contacts, microphone audio, camera input, or precise geographic location.
- **No Logins & No Social Chat:** All gameplay works offline without registration, sign-in walls, free-text chat, or user-generated content.
- **No iOS Cross-App Tracking (`NSPrivacyTracking = false`):** On iOS and iPadOS, Apple App Tracking Transparency (`IDFA`) is never requested or accessed.
- **Transparent Ad Consent (Google UMP):** On the free tier, optional advertisements are served by Google AdMob after gathering consent via the Google User Messaging Platform (**UMP**) SDK where required, with an in-app **Ad Privacy Choices** control on the Main Menu.

---

## 2. Information Processed & Stored

### A. Local Save Integrity & Optional Platform Cloud Sync
- **Data Stored:** Unlocked cartoon vehicles, paint wraps, blaster levels, coins, career points, Holo-Pogs, daily quest progress, and audio or accessibility preferences.
- **Local Security:** Stored locally inside the app sandbox with cryptographic HMAC-SHA256 integrity verification backed by **Apple Keychain** (iOS/iPadOS) or **Android Keystore** (Android).
- **Optional Platform Cloud Sync:** If your device is signed into **Apple iCloud / Game Center** (iOS/iPadOS) or **Google Play Games Services / Android Auto Backup** (Android), your save progress, high-score leaderboards, and achievements sync directly through Apple's or Google's native platform services under their respective privacy policies. PEBCAK Consulting LLC never receives or stores your Apple ID, Google account, or save payloads on any external server.

### B. Advertising, UMP Consent & Ad-Free Passes (Free Tier Only)
- **Partner:** Google AdMob (Google Mobile Ads SDK) with Google User Messaging Platform (**UMP**) consent management.
- **Delayed Initialization:** Measurement and SDK startup remain paused (`GADDelayAppMeasurementInit = true` on iOS; `DELAY_APP_MEASUREMENT_INIT = true` on Android) until UMP consent flow completion on the free tier, and never initialize when a permanent ad-free entitlement is active.
- **Data Handled by AdMob (Free Tier Only):** When ads are active on the free tier, the Google Mobile Ads SDK may collect and process your Google Advertising ID (`AD_ID` on Android; contextual non-tracking ads with `NSPrivacyTracking = false` on iOS/iPadOS), coarse IP-derived location, ad-interaction events (impressions and clicks), and SDK diagnostics for ad delivery, measurement, and fraud prevention, subject to your UMP consent choices in the EEA, UK, Switzerland, and applicable US states.
- **Partner Disclosures:** See [How Google uses information from sites or apps that use our services](https://policies.google.com/technologies/partner-sites){:rel="noopener noreferrer"} and the [Google Privacy Policy](https://policies.google.com/privacy){:rel="noopener noreferrer"}.
- **User Controls & Permanent Ad Removal:**
  - Tap **PRIVACY** or **Ad Privacy Choices** inside the Main Menu (when applicable in your region) to review or update your UMP consent preferences at any time.
  - Reset or delete your Advertising ID in **Android Settings -> Security & privacy -> Privacy -> Ads**.
  - Activate free **1-Hour** or **6-Hour Ad-Free Passes** in-app, or permanently disable all advertisements via the one-time **Radical Club Pro** unlock (`com.pebcakconsulting.radicalrush.pro.lifetime`).

### C. In-App Purchases
- **Platform Billing:** All purchases and restores (`com.pebcakconsulting.radicalrush.pro.lifetime` and `com.pebcakconsulting.radicalrush.starterpack`) are processed exclusively by **Apple StoreKit 2** (iOS/iPadOS) or **Google Play Billing** (Android). PEBCAK Consulting LLC never sees or stores payment card numbers or billing addresses.
- **Verification Gate:** Store purchase actions, external links, and **Restore Purchases** buttons are protected behind an arithmetic verification prompt to prevent accidental taps.

---

## 3. Children's Privacy & Data Deletion

- **General Audience Policy:** Radical Rush is a general-audience arcade runner (`13+` on Google Play) and is not directed to children under 13 (or under 16 in applicable jurisdictions). We do not knowingly collect personal information from children. If you believe a child has sent personal information via a support email, please contact [support@pebcakconsulting.com](mailto:support@pebcakconsulting.com) and we will delete that correspondence promptly.
- **Local & Cloud Data Deletion:** You can delete all local game progress at any time by uninstalling *Radical Rush* or clearing app storage in device settings, and you can manage or delete platform cloud save data directly in your Apple iCloud / Game Center or Google Play Games account settings.

---

## 4. Contact Information

**PEBCAK Consulting LLC**  
Email: [support@pebcakconsulting.com](mailto:support@pebcakconsulting.com) | [sonofagl1tch@pebcakconsulting.com](mailto:sonofagl1tch@pebcakconsulting.com)  
Website: [https://pebcak-consulting-llc.github.io/radical-rush/]({{ "/radical-rush/" | relative_url }})

---

[Back to Home]({{ "/" | relative_url }}) &bull; [Radical Rush Overview]({{ "/radical-rush/" | relative_url }}) &bull; [Support]({{ "/radical-rush/support/" | relative_url }}) &bull; [Terms of Use]({{ "/radical-rush/terms/" | relative_url }})
