---
layout: page
title: Radical Rush - Privacy Policy
permalink: /pebcak-consulting-llc/radical-rush/privacy/
---

# Radical Rush: Privacy Policy

**Effective Date:** November 18, 2026  
**Last Updated:** December 17, 2026  
**Application:** Radical Rush / Radical Rush 90s (`com.pebcakconsulting.radicalrush`, iOS, iPadOS, Android)  
**Publisher:** PEBCAK Consulting LLC  
**Developer Contact:** [support@pebcakconsulting.com](mailto:support@pebcakconsulting.com) | [sonofagl1tch@pebcakconsulting.com](mailto:sonofagl1tch@pebcakconsulting.com)  

---

## 1. Executive Summary

PEBCAK Consulting LLC ("we", "us", or "our") builds **Radical Rush** as a general-audience arcade runner (`13+` on Google Play) with local-first gameplay, a first-launch Neutral Age Screen, and clear privacy controls:

- **Zero Custom Servers & Zero Personal Accounts:** We operate zero custom backend servers and never request, collect, store, or transmit names, email addresses, phone numbers, photos, contacts, microphone audio, camera input, or precise geographic location.
- **No Logins & No Social Chat:** All gameplay works offline without registration, sign-in walls, free-text chat, or user-generated content.
- **First-Launch Neutral Age Screen (Age-Gate Safeguard):** On first launch, before any advertising or game-service SDK initializes, the app asks for birth month and year on a neutral screen. The birth month and year are evaluated ephemerally in device memory and immediately discarded; they are never stored or transmitted.
- **No iOS Cross-App Tracking (`NSPrivacyTracking = false`):** On iOS and iPadOS, Apple App Tracking Transparency (`IDFA`) is never requested or accessed.

---

## 2. Information Processed & Stored

### A. Local Save Integrity & Optional Platform Cloud Sync (Ages 13+ Only)
- **Data Stored Locally:** Unlocked cartoon vehicles, paint wraps, blaster levels, coins, career points, Holo-Pogs, daily quest progress, audio or accessibility preferences, and a device-local boolean flag indicating whether the age screen has been completed.
- **Local Security:** Stored locally inside the app sandbox with cryptographic HMAC-SHA256 integrity verification backed by **Apple Keychain** (iOS/iPadOS) or **Android Keystore** (Android).
- **Under-13 Local-Only Protection:** When a player is under 13, all saves and trophies remain strictly on-device. Cloud save sync, global leaderboards, and social game services are disabled and never transmit data off the device.
- **Optional Platform Cloud Sync (Ages 13+):** For players aged 13 and older whose device is signed into **Apple iCloud / Game Center** (iOS/iPadOS) or **Google Play Games Services / Android Auto Backup** (Android), save progress, high-score leaderboards, and achievements may sync directly through Apple's or Google's native platform services under their respective privacy policies. PEBCAK Consulting LLC never receives or stores your Apple ID, Google account, or save payloads on any external server.

### B. Advertising, Neutral Age Routing & Ad-Free Passes (Free Tier Only)
- **Partners:** **Unity LevelPlay (Unity Technologies: Unity Ads and ironSource Ads)** on `v2.0.1+` builds, and **Google AdMob (Google Mobile Ads SDK)** with Google User Messaging Platform (**UMP**) consent management on earlier builds (`v2.0.0` and prior, and optionally as a future mediated bidder).
- **Pre-Initialization Gating:** Advertising and measurement SDK startup remain paused until the Neutral Age Screen completes (on `v2.0.1+`, `LevelPlay.init` is only called after age verification; on earlier AdMob builds, `GADDelayAppMeasurementInit = true` on iOS and `DELAY_APP_MEASUREMENT_INIT = true` on Android), and never initialize when a permanent ad-free entitlement is active.
- **Players Under 13 (Child-Directed Protection):**
  - On **Unity LevelPlay builds (`v2.0.1+`)**, the third-party advertising SDK is **not initialized at all** for under-13 sessions; zero third-party ads are requested or displayed, and only on-device PEBCAK house info cards appear.
  - On **earlier Google AdMob builds (`v2.0.0` and prior)**, before `MobileAds` initializes, the app configures `AgeRestrictedTreatment.child` and `MaxAdContentRating.g`, and every ad request passes `nonPersonalizedAds: true` so only contextual, non-personalized, G-rated Families-compliant ads serve with Advertising IDs withheld. Behavioral consent prompts are never shown to children.
- **Players Aged 13+ (General-Audience Mode):** On the free tier, the app applies `MaxAdContentRating.t` / `is_child_directed = false` and passes applicable privacy consent flags (GDPR and US state `do_not_sell` / Google UMP where required). Subject to your consent choices, the active ad SDK (Unity LevelPlay / Unity Ads / ironSource Ads, or Google Mobile Ads on earlier builds) may collect and share your Android Advertising ID (`AD_ID` on Android; contextual non-tracking ads with `NSPrivacyTracking = false` on iOS/iPadOS), device and user identifiers, coarse IP-derived location, ad-interaction events and app-usage times (impressions, clicks, and retention signals), installed app-store package checks on Android (used by Unity Ads for app functionality, ad delivery, attribution, analytics, and fraud prevention), in-app purchase history signals (via Google Play Billing / StoreKit transaction telemetry for analytics and ad measurement), and SDK diagnostics for app functionality, ad delivery, analytics, and fraud prevention.
- **Partner Disclosures:** See the [Unity Game Player and App User Privacy Policy](https://unity.com/legal/game-player-and-app-user-privacy-policy){:rel="noopener noreferrer"}, [How Google uses information from sites or apps that use our services](https://policies.google.com/technologies/partner-sites){:rel="noopener noreferrer"}, and the [Google Privacy Policy](https://policies.google.com/privacy){:rel="noopener noreferrer"}.
- **User Controls & Permanent Ad Removal:**
  - Players aged 13+ can tap **PRIVACY** or **Ad Privacy Choices** inside the Main Menu or Settings to review or update ad privacy and consent preferences (GDPR/CCPA on `v2.0.1+`, or Google UMP on earlier builds where applicable) at any time.
  - Reset or delete your Advertising ID in **Android Settings -> Security & privacy -> Privacy -> Ads**.
  - Activate free **1-Hour** or **6-Hour Ad-Free Passes** in-app, or permanently disable all advertisements via the one-time **Radical Club Pro** unlock (`com.pebcakconsulting.radicalrush.pro.lifetime`).

### C. In-App Purchases & Parental Gate
- **Platform Billing:** All purchases and restores (`com.pebcakconsulting.radicalrush.pro.lifetime` and `com.pebcakconsulting.radicalrush.starterpack`) are processed exclusively by **Apple StoreKit 2** (iOS/iPadOS) or **Google Play Billing** (Android). PEBCAK Consulting LLC never sees or stores payment card numbers or billing addresses.
- **Parental Verification Gate:** For players under 13, all store purchase buttons and **Restore Purchases** actions are locked behind a randomized adult arithmetic verification challenge (`ParentalGateDialog`).

---

## 3. Children's Privacy & Data Deletion

- **Children's Privacy:** Radical Rush is intended for general audiences aged 13 and older (`13+` on Google Play) and is not directed to children under 13 (or under the applicable digital age of consent). As an extra safeguard, the first-launch Neutral Age Screen keeps players who indicate they are under 13 strictly local-only without initializing third-party ad SDKs, and birth month and year are never persisted or transmitted. We do not knowingly collect, store, or share personal information from children under 13. If you are a parent or guardian and believe your child has sent personal information via a support email, please contact [support@pebcakconsulting.com](mailto:support@pebcakconsulting.com) and we will delete that correspondence promptly.
- **Local & Cloud Data Deletion:** You can delete all local game progress and reset the Neutral Age Screen at any time by uninstalling *Radical Rush* or clearing app storage in device settings. Players aged 13+ can also manage or delete platform cloud save data directly in their Apple iCloud / Game Center or Google Play Games account settings.

---

## 4. Contact Information

**PEBCAK Consulting LLC**  
Email: [support@pebcakconsulting.com](mailto:support@pebcakconsulting.com) | [sonofagl1tch@pebcakconsulting.com](mailto:sonofagl1tch@pebcakconsulting.com)  
Website: [https://pebcak-consulting-llc.github.io/radical-rush/]({{ "/radical-rush/" | relative_url }})

---

[Back to Home]({{ "/" | relative_url }}) &bull; [Radical Rush Overview]({{ "/radical-rush/" | relative_url }}) &bull; [Support]({{ "/radical-rush/support/" | relative_url }}) &bull; [Terms of Use]({{ "/radical-rush/terms/" | relative_url }})
