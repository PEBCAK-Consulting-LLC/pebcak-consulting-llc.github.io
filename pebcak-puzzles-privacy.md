---
layout: page
title: PEBCAK Puzzles - Privacy Policy
permalink: /pebcak-puzzles/privacy/
---

# PEBCAK Puzzles: Privacy Policy

**Effective Date:** November 20, 2026  
**Last Updated:** December 17, 2026  
**Application:** PEBCAK Puzzles (`com.pebcakconsulting.pebcakpuzzles`, iOS, iPadOS, Android)  
**Publisher:** PEBCAK Consulting LLC  
**Developer Contact:** [support@pebcakconsulting.com](mailto:support@pebcakconsulting.com) | [sonofagl1tch@pebcakconsulting.com](mailto:sonofagl1tch@pebcakconsulting.com)  

---

## 1. Executive Summary

PEBCAK Consulting LLC ("we", "us", or "our") designs **PEBCAK Puzzles** around local-first execution and transparent user privacy controls:

- **Zero Custom Servers & Zero Personal Accounts:** We operate zero custom backend servers and never collect, store, or transmit names, email addresses, phone numbers, photos, contacts, microphone audio, camera input, or precise geographic location.
- **100% Offline Gameplay:** All 52 puzzle modes and 4,500 pre-verified local SQLite catalog puzzles run locally on your device without registration, sign-in walls, chat, or user-generated content.
- **No iOS Cross-App Tracking (`NSPrivacyTracking = false`):** On iOS and iPadOS, Apple App Tracking Transparency (`IDFA`) is never requested or accessed.
- **Transparent Ad Privacy Controls:** On the free tier, `v2.3.0+` builds serve advertisements through **Unity LevelPlay** (Unity Ads primary, with a dormant Google AdMob mediated adapter kept disabled until activated in mediation), and earlier builds (`v2.2.1` and prior) use Google AdMob with Google User Messaging Platform (**UMP**). An in-app **Ad Privacy Choices** option is provided in Settings.

---

## 2. Information Processed & Stored

### A. Local Save Vault & Optional Platform Cloud Sync
- **Data Stored Locally:** Solved puzzle counts, active board state, Passport Stamps, Merit Badges, Traveler Rank XP, Coins, active play-time odometer counters, and visual or audio accessibility preferences.
- **Hardware-Backed Integrity:** Stored locally inside your app sandbox with HMAC-SHA256 integrity verification backed by **Apple Keychain** (iOS/iPadOS) or **Android Keystore** (Android).
- **Optional Platform Sync:** If signed into **Apple iCloud / Game Center** (iOS/iPadOS) or **Android Auto Backup / Google Play Games** (Android), progress and high-score leaderboards sync directly through Apple's or Google's native platform services under their respective privacy policies. PEBCAK Consulting LLC never receives or accesses your Apple ID, Google account, or save files.

### B. Advertising, Privacy Consent & Ad-Free Flight Passes (Free Tier Only)
- **Partners:** **Unity LevelPlay (Unity Technologies: Unity Ads and ironSource Ads)** on `v2.3.0+` builds, alongside a dormant **Google AdMob** mediated adapter bundled solely as an optional future fallback (disabled in mediation unless activated). Earlier builds (`v2.2.1` and prior) use **Google AdMob (Google Mobile Ads SDK)** with Google User Messaging Platform (**UMP**) consent management.
- **Delayed Initialization:** Measurement flags remain paused at launch (`GADDelayAppMeasurementInit = true` on iOS; `DELAY_APP_MEASUREMENT_INIT = true` on Android). On `v2.3.0+`, `LevelPlay.init` runs only after the first frame on the free tier with default-safe privacy flags applied first (GDPR personalized-ad consent off by default, CCPA/US state opt-out supported), and third-party ad SDK initialization is skipped whenever **PEBCAK Puzzles Pro** or an active Ad-Free Flight Pass suppresses ads. On earlier AdMob builds, startup waits for UMP consent gathering.
- **Data Handled by Ad Partners (Free Tier Only):** When ads are active on the free tier, the active advertising SDK (Unity LevelPlay / Unity Ads / ironSource Ads, and Google Mobile Ads if active as fallback or on earlier builds) may collect and share your Android Advertising ID (`AD_ID` on Android; contextual non-tracking ads with `NSPrivacyTracking = false` on iOS/iPadOS), device and user identifiers, coarse IP-derived location, ad-interaction events and app-usage times (impressions, clicks, and retention signals), installed app-store package checks on Android (used by Unity Ads for app functionality, ad delivery, attribution, analytics, and fraud prevention), in-app purchase history signals (via Google Play Billing / StoreKit transaction telemetry for analytics and ad measurement), and SDK diagnostics and crash logs for app functionality, ad delivery, analytics, and fraud prevention, subject to your consent choices.
- **Partner Disclosures:** See the [Unity Game Player and App User Privacy Policy](https://unity.com/legal/game-player-and-app-user-privacy-policy){:rel="noopener noreferrer"}, [How Google uses information from sites or apps that use our services](https://policies.google.com/technologies/partner-sites){:rel="noopener noreferrer"}, and the [Google Privacy Policy](https://policies.google.com/privacy){:rel="noopener noreferrer"}.
- **User Controls & Permanent Ad Removal:**
  - Open **Settings -> Ad Privacy Choices** inside the app to review or update your ad privacy and consent preferences (GDPR personalized ads and US state CCPA do-not-sell/share toggles on `v2.3.0+`, or Google UMP on earlier builds where applicable) at any time.
  - Reset or delete your Advertising ID in **Android Settings -> Security & privacy -> Privacy -> Ads**.
  - Claim free **1-Hour** or **6-Hour Ad-Free Flight Passes** in-app, or permanently disable all ads via the one-time **PEBCAK Puzzles Pro** (`com.pebcakconsulting.pebcakpuzzles.pro.lifetime`) unlock.

### C. In-App Purchases
- Purchase buttons and restore-purchase actions are protected behind a multiplication verification gate to prevent accidental taps.
- Purchases and restores are processed natively by **Apple StoreKit** or **Google Play Billing**. PEBCAK Consulting LLC never receives payment card numbers or billing details.

---

## 3. Data Deletion, Children's Privacy & Contact

- **Data Deletion:** Uninstalling the application deletes all local sandbox data from your device immediately. Optional iCloud or Google cloud backups can be managed or deleted directly in your device system settings.
- **Children's Privacy:** PEBCAK Puzzles is a general-audience puzzle book (`13+` on Google Play) and is not directed to children under 13 (or under 16 in applicable jurisdictions). We do not knowingly collect personal information from children. If you believe a child has sent personal information via a support email, contact [support@pebcakconsulting.com](mailto:support@pebcakconsulting.com) and we will promptly delete that message.

---

[PEBCAK Puzzles Home]({{ "/pebcak-puzzles/" | relative_url }}) &bull; [Support]({{ "/pebcak-puzzles/support/" | relative_url }}) &bull; [Terms of Use]({{ "/pebcak-puzzles/terms/" | relative_url }})
