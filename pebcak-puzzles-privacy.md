---
layout: page
title: PEBCAK Puzzles - Privacy Policy
permalink: /pebcak-puzzles/privacy/
---

# PEBCAK Puzzles: Privacy Policy

**Effective Date:** November 20, 2026  
**Last Updated:** December 2, 2026  
**Application:** PEBCAK Puzzles (`com.pebcakconsulting.pebcakpuzzles`, iOS, iPadOS, Android)  
**Publisher:** PEBCAK Consulting LLC  
**Developer Contact:** [support@pebcakconsulting.com](mailto:support@pebcakconsulting.com) | [sonofagl1tch@pebcakconsulting.com](mailto:sonofagl1tch@pebcakconsulting.com)  

---

## 1. Executive Summary

PEBCAK Consulting LLC ("we", "us", or "our") designs **PEBCAK Puzzles** around local-first execution and transparent user privacy controls:

- **Zero Custom Servers & Zero Personal Accounts:** We operate zero custom backend servers and never collect, store, or transmit names, email addresses, phone numbers, photos, contacts, microphone audio, camera input, or precise geographic location.
- **100% Offline Gameplay:** All 30 puzzle modes and 1,200 local SQLite catalog pages run locally on your device without registration, sign-in walls, chat, or user-generated content.
- **No iOS Cross-App Tracking (`NSPrivacyTracking = false`):** On iOS and iPadOS, Apple App Tracking Transparency (`IDFA`) is never requested or accessed.
- **Transparent Ad Consent (Google UMP):** On the free tier, advertisements are served by Google AdMob after gathering consent via the Google User Messaging Platform (**UMP**) SDK where required, with an in-app **Ad Privacy Choices** option in Settings.

---

## 2. Information Processed & Stored

### A. Local Save Vault & Optional Platform Cloud Sync
- **Data Stored Locally:** Solved puzzle counts, active board state, Passport Stamps, Merit Badges, Traveler Rank XP, Coins, active play-time odometer counters, and visual or audio accessibility preferences.
- **Hardware-Backed Integrity:** Stored locally inside your app sandbox with HMAC-SHA256 integrity verification backed by **Apple Keychain** (iOS/iPadOS) or **Android Keystore** (Android).
- **Optional Platform Sync:** If signed into **Apple iCloud / Game Center** (iOS/iPadOS) or **Android Auto Backup / Google Play Games** (Android), progress and high-score leaderboards sync directly through Apple's or Google's native platform services under their respective privacy policies. PEBCAK Consulting LLC never receives or accesses your Apple ID, Google account, or save files.

### B. Advertising, UMP Consent & Ad-Free Flight Passes (Free Tier Only)
- **Partner:** Google AdMob (Google Mobile Ads SDK) with Google User Messaging Platform (**UMP**) consent management.
- **Delayed Initialization:** Measurement and SDK startup remain paused (`GADDelayAppMeasurementInit = true` on iOS; `DELAY_APP_MEASUREMENT_INIT = true` on Android) until UMP consent flow completion on the free tier, and never initialize for Pro users.
- **Data Handled by AdMob (Free Tier Only):** When ads are active on the free tier, the Google Mobile Ads SDK may collect and process your Google Advertising ID (`AD_ID` on Android; contextual non-tracking ads with `NSPrivacyTracking = false` on iOS/iPadOS), coarse IP-derived location, ad-interaction events (impressions and clicks), and SDK diagnostics for ad delivery, measurement, and fraud prevention, subject to your UMP consent choices in the EEA, UK, Switzerland, and applicable US states.
- **Partner Disclosures:** See [How Google uses information from sites or apps that use our services](https://policies.google.com/technologies/partner-sites){:rel="noopener noreferrer"} and the [Google Privacy Policy](https://policies.google.com/privacy){:rel="noopener noreferrer"}.
- **User Controls & Permanent Ad Removal:**
  - Open **Settings -> Ad Privacy Choices** inside the app (when applicable in your region) to review or update your UMP consent preferences at any time.
  - Reset or delete your Advertising ID in **Android Settings -> Security & privacy -> Privacy -> Ads**.
  - Claim free **1-Hour** or **6-Hour Ad-Free Flight Passes** in-app, or permanently disable all ads and AdMob SDK initialization via the one-time **PEBCAK Puzzles Pro** (`com.pebcakconsulting.pebcakpuzzles.pro.lifetime`) unlock.

### C. In-App Purchases
- All external links, purchase buttons, and restore-purchase actions are protected behind a multiplication verification gate to prevent accidental taps.
- Purchases and restores are processed natively by **Apple StoreKit** or **Google Play Billing**. PEBCAK Consulting LLC never receives payment card numbers or billing details.

---

## 3. Data Deletion, Children's Privacy & Contact

- **Data Deletion:** Uninstalling the application deletes all local sandbox data from your device immediately. Optional iCloud or Google cloud backups can be managed or deleted directly in your device system settings.
- **Children's Privacy:** PEBCAK Puzzles is a general-audience puzzle book (`13+` on Google Play) and is not directed to children under 13 (or under 16 in applicable jurisdictions). We do not knowingly collect personal information from children. If you believe a child has sent personal information via a support email, contact [support@pebcakconsulting.com](mailto:support@pebcakconsulting.com) and we will promptly delete that message.

---

[PEBCAK Puzzles Home]({{ "/pebcak-puzzles/" | relative_url }}) &bull; [Support]({{ "/pebcak-puzzles/support/" | relative_url }}) &bull; [Terms of Use]({{ "/pebcak-puzzles/terms/" | relative_url }})
