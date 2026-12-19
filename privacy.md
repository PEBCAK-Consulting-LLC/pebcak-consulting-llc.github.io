---
layout: page
title: Privacy Policy
permalink: /privacy/
---

# PEBCAK Consulting LLC - Privacy Policy

**Effective Date:** October 1, 2026  
**Last Updated:** December 17, 2026  
**Applications Covered:** Layer8Focus (`com.pebcakconsulting.layer8focus`, Android, Wear OS, iOS, iPadOS, watchOS, macOS, visionOS)  
**Publisher:** PEBCAK Consulting LLC  
**Contact Email:** [support@pebcakconsulting.com](mailto:support@pebcakconsulting.com) | [layer8focus@pebcakconsulting.com](mailto:layer8focus@pebcakconsulting.com) | [sonofagl1tch@pebcakconsulting.com](mailto:sonofagl1tch@pebcakconsulting.com)  

> **Dedicated Per-App Privacy Policies:**  
> - **[Mepp: Mise en Place (`com.pebcakconsulting.mepp`)]({{ "/mepp/privacy/" | relative_url }})** &bull; **[PEBCAK Puzzles (`com.pebcakconsulting.pebcakpuzzles`)]({{ "/pebcak-puzzles/privacy/" | relative_url }})** &bull; **[Radical Rush (`com.pebcakconsulting.radicalrush`)]({{ "/radical-rush/privacy/" | relative_url }})**  
> - **[Wicked P.I. (`com.pebcakconsulting.wickedpi`)]({{ "/wickedpi/privacy/" | relative_url }})** &bull; **[Farm Friends: Overworld Rescue (`com.pebcakconsulting.farmfriends`, COPPA)]({{ "/farmfriends/privacy/" | relative_url }})**

---

## Portfolio Ad Consent Summary (`PEBCAK Puzzles`, `Wicked P.I.`, `Mepp`, `Radical Rush`)

**PEBCAK Puzzles**, **Wicked P.I.**, and **Mepp** are general-audience applications (`13+` on Google Play) with local-first storage and zero custom backend servers:

- **Zero Custom Servers, Zero Mandatory Accounts & Zero PII:** Gameplay and vaults run locally on your device without registration or sign-in walls.
- **General-Audience Puzzle Book (`PEBCAK Puzzles`):** On `v2.3.0+` builds, free-tier ads are served by **Unity LevelPlay (Unity Technologies: Unity Ads and ironSource Ads)** with a dormant **Google AdMob** mediated adapter bundled for optional future fallback (disabled in mediation unless activated), using delayed startup (`GADDelayAppMeasurementInit = true` / `DELAY_APP_MEASUREMENT_INIT = true`), `AD_ID` on Android, contextual non-tracking ads on iOS (`NSPrivacyTracking = false`), and an in-app **Ad Privacy Choices** control (GDPR/CCPA; earlier `v2.2.1` and prior builds use Google AdMob with UMP). On Android, Unity Ads also checks installed app-store packages and processes device/user identifiers, coarse location, ad-interaction and usage telemetry, diagnostics, and Play Billing purchase-history signals as detailed in the standalone **[PEBCAK Puzzles Privacy Policy]({{ "/pebcak-puzzles/privacy/" | relative_url }})**.
- **General-Audience Mystery Game (`Wicked P.I.`):** On `v5.0.0+` builds, optional free-tier ads are served by **Unity LevelPlay (Unity Technologies: Unity Ads and ironSource Ads)** with a dormant **Google AdMob** mediated adapter bundled for optional future fallback (disabled in mediation unless activated), using delayed startup (`GADDelayAppMeasurementInit = true` / `DELAY_APP_MEASUREMENT_INIT = true`), `AD_ID` on Android, contextual non-tracking ads on iOS (`NSPrivacyTracking = false`), and an in-app **Ad Privacy Choices** control (GDPR/CCPA; earlier `v4.5.2` and prior builds use Google AdMob with UMP). On Android, Unity Ads also checks installed app-store packages and processes device/user identifiers, coarse location, ad-interaction and usage telemetry, diagnostics, and Play Billing purchase-history signals as detailed in the standalone **[Wicked P.I. Privacy Policy]({{ "/wickedpi/privacy/" | relative_url }})**.
- **General-Audience Personal Vault (`Mepp`):** On `v1.5.1+` builds, free-tier ads are served by **Unity LevelPlay (Unity Technologies: Unity Ads and ironSource Ads)** with a dormant **Google AdMob** mediated adapter bundled for optional future fallback (disabled in mediation unless activated), using Pro-first delayed startup (`GADDelayAppMeasurementInit = true` on iOS; `DELAY_APP_MEASUREMENT_INIT = true` on Android), `AD_ID` on Android, contextual non-tracking ads on iOS (`NSPrivacyTracking = false`), and an in-app **Ad Privacy Choices** control (GDPR/CCPA; earlier `v1.5.0` and prior builds use Google AdMob with UMP). On Android, Unity Ads also checks installed app-store packages and processes device/user identifiers, coarse location, ad-interaction and usage telemetry, diagnostics, and Play Billing purchase-history signals as detailed in the standalone **[Mepp Privacy Policy]({{ "/mepp/privacy/" | relative_url }})**.
- **General-Audience Arcade Game (`Radical Rush`):** **Radical Rush** (`com.pebcakconsulting.radicalrush`) is a general-audience game (`13+` on Google Play) that retains a first-launch Neutral Age Screen as a safeguard prior to any SDK initialization so players who indicate they are under 13 stay local-only with parent-gated IAP (skipping third-party ad SDK initialization on Unity LevelPlay `v2.0.1+` builds, and using child-directed `G`-rated non-personalized ads on earlier AdMob builds). Players aged 13+ receive **Unity LevelPlay (Unity Technologies: Unity Ads and ironSource Ads)** on `v2.0.1+` builds (or Google AdMob on earlier builds, and optionally as a future mediated bidder) with applicable privacy consent controls; on Android, Unity Ads also checks installed app-store packages and processes device/user identifiers, coarse location, ad-interaction and usage telemetry, diagnostics, and Play Billing purchase-history signals as detailed in the standalone **[Radical Rush Privacy Policy]({{ "/radical-rush/privacy/" | relative_url }})**.
- **COPPA Child-Directed Game:** **Farm Friends: Overworld Rescue** remains strictly child-directed (`v1.5.0+` builds use **Unity LevelPlay** with **Unity Ads** bidding configured for Apple Kids Category and Google Designed for Families, plus a dormant Google AdMob mediated fallback, locked pre-initialization with `COPPA = true`, `is_child_directed = true`, `is_deviceid_optout = true`, `Google_Family_Self_Certified_SDKS = true`, and `MAX_AD_CONTENT_RATING_G`, with `AD_ID` removed on Android and zero iOS ATT tracking; earlier `v1.4.0` and prior builds use Google AdMob directly). See its standalone **[Farm Friends Privacy Policy]({{ "/farmfriends/privacy/" | relative_url }})**.

---

## 1. Executive Summary & Zero-Knowledge Architecture

PEBCAK Consulting LLC ("we", "us", or "our") is dedicated to protecting your fundamental right to digital privacy. As cybersecurity professionals, we design software based on the principle of **Zero-Knowledge Architecture** and **Local-First Processing**:

- **No Remote Account Required:** You can use all core interval timer features without creating an account or providing any personal information.
- **Hardware-Backed Encryption at Rest:** All timer logs, intervals, streaks, and preferences are stored exclusively on your local device and encrypted using hardware-accelerated **AES-256-GCM**.
- **No Data Brokering or Selling:** We do not sell or rent your personal information or productivity telemetry to data brokers. On the free tier of Layer8Focus (Android and iOS/iPadOS), advertisements are served by **Unity LevelPlay (Unity Ads and ironSource Ads)** on `v1.1.6+` (iOS) and `v1.1.4+` (Android) builds with a dormant **Google AdMob** mediated adapter bundled for optional future fallback (earlier builds use Google AdMob with UMP), as disclosed in Section 2.E below, and can be disabled via optional rewarded passes or the Pro Operator upgrade.
- **Zero-Knowledge Cloud Backups:** If you choose to back up your data to Google Drive or iCloud, your data is encrypted locally on your device with your master passphrase using **AES-256-GCM** and **PBKDF2** (100,000 hashing rounds) *before* transmission. Neither PEBCAK Consulting LLC nor cloud storage providers possess the key to decrypt your vaults.

---

## 2. Information We Process and How We Use It

### A. Focus Session Telemetry (Local Only)
- **Data Points:** Interval durations, completed work and break sessions, custom routine configurations, streaks, and achievement badges.
- **Storage:** Stored locally in an encrypted database (Room with Android Keystore on Android; SwiftData/UserDefaults with Keychain on Apple platforms).
- **Access:** This telemetry remains exclusively on your device.

### B. Google Drive Cloud Vault Backup (Optional - Android)
- **Data Points:** Encrypted application state archive (`.l8bak`).
- **Google API Scopes:** Layer8Focus utilizes restricted app data scopes (`drive.appdata` / `drive.file`) to read and write backup archives created strictly by the application.
- **Security:** Files are encrypted with user-defined passphrases via AES-256-GCM. Unencrypted data is never transmitted.
- **Google API Limited Use Disclosure:** Layer8Focus's use and transfer to any other app of information received from Google APIs will adhere to the [Google API Services User Data Policy](https://developers.google.com/terms/api-services-user-data-policy){:rel="noopener noreferrer"}, including the Limited Use requirements.

### C. Health & Wellness Data Integration (Optional)
- **Platforms:** Android Health Connect (Android only; the iOS/iPadOS app does not access Apple Health).
- **Data Points:** Completed focus and meditation blocks written as **Mindful Sessions** (`WRITE_MINDFULNESS`) and **Exercise Sessions** (`WRITE_EXERCISE`).
- **Policy Compliance:** 
  - Access requires your explicit runtime system authorization.
  - Health data is written exclusively to your personal on-device health store to consolidate wellness metrics.
  - We **never** read your unrelated medical records or third-party health metrics.
  - We **never** transfer, share, or sell health data to advertising platforms, data brokers, or information resellers.

### D. Wear OS & Apple Watch Synchronization
- **Data Points:** Active countdown status, remaining seconds, interval phase, and current routine presets.
- **Transport:** Exchanged directly between your phone and paired watch via local Bluetooth / Wi-Fi peer connections using the official Google Play Services Wearable Data Layer (`Wearable.DataClient`) or Apple WatchConnectivity framework.
- **Security:** Data is ephemeral and stays within your personal device ecosystem.

### E. Advertising & Rewarded Access Passes (Android and iOS/iPadOS)
- **Primary Partner (`v1.1.6+` iOS / `v1.1.4+` Android):** **Unity LevelPlay** (Unity Technologies: **Unity Ads** and **ironSource Ads**) with a dormant **Google AdMob** mediated adapter bundled for optional future fallback (disabled in mediation unless activated; earlier builds use Google AdMob directly with Google UMP). Companion targets (Apple Watch, Wear OS, and home-screen widgets) never load or initialize ad SDKs.
- **Usage:** The free tier of Layer8Focus displays banner and interstitial advertisements and offers optional rewarded video advertisements (for example, watching an optional short clip to earn 1 hour or 6 hours of ad-free deep work).
- **Data Handled by Unity LevelPlay, Unity Ads, and (if active) Google AdMob:** When ads are active on the free tier, the ad mediation and network SDKs may collect and share:
  - Device and user identifiers (Google Advertising ID and App Set ID on Android; IDFV and contextual non-tracking signals on iOS with `NSPrivacyTracking = false`),
  - Coarse location derived from IP address,
  - Ad-interaction, product-interaction, and app usage telemetry,
  - Installed app-store package checks on Android (used by Unity Ads for ad delivery and fraud prevention),
  - Store purchase-history signals (non-PII entitlement/transaction events for ad attribution and fraud prevention), and
  - SDK crash logs and performance diagnostics.
  All advertising network traffic is encrypted in transit over HTTPS/TLS. Your local focus logs, encrypted vaults, passphrases, and Health Connect entries are never shared with ad SDKs.
- **Partner Disclosures:** See the [Unity Privacy Policy](https://unity.com/legal/game-player-and-app-user-privacy-policy){:rel="noopener noreferrer"}, [ironSource / LevelPlay Privacy Policy](https://developers.is.com/ironsource-mobile/air/ironsource-mobile-privacy-policy/){:rel="noopener noreferrer"}, [How Google uses information from sites or apps that use our services](https://policies.google.com/technologies/partner-sites){:rel="noopener noreferrer"}, and the [Google Privacy Policy](https://policies.google.com/privacy){:rel="noopener noreferrer"}.
- **User Control:** Use the in-app **Ad Privacy Choices** setting (GDPR/CCPA opt-out and UMP consent where applicable). On Android, you can also reset or delete your Advertising ID via **Settings -> Google -> Ads**. On iOS/iPadOS, manage tracking via **Settings -> Privacy & Security -> Tracking** and limit ad personalization at [Google Ads Settings](https://adssettings.google.com){:rel="noopener noreferrer"}. You can permanently disable all advertisements with the optional Pro Operator upgrade.

### F. Application Diagnostics and Crash Telemetry
- **Tool:** Firebase Crashlytics.
- **Data Collected:** Anonymous stack traces, operating system versions, device hardware models, and failure timestamps.
- **Privacy Assurance:** Crash reports never contain user session notes, passphrases, or health metrics.

---

## 3. Data Retention and Deletion Rights

You have complete sovereignty over your data:

- **Local Data Erasure:** You can purge all application state, presets, and streak history instantly by navigating to **Settings -> Data Privacy -> Erase All Data**, or by clearing application cache and storage in your device settings.
- **Cloud Backup Removal:** You can delete your encrypted backup archives at any time directly through the Layer8Focus Cloud Vault manager or by removing the application data from your Google Drive / iCloud Drive settings.
- **Account Disconnection:** You can revoke Google Sign-In authorizations granted to Layer8Focus at any time via your [Google Account Security Permissions](https://myaccount.google.com/permissions){:rel="noopener noreferrer"}.

---

## 4. Security Architecture

As security practitioners, we enforce multi-layered defense mechanisms:
- **AES-256-GCM** hardware-backed encryption keys generated and retained inside the secure hardware enclave / Android Keystore.
- **PBKDF2-HMAC-SHA256** with 100,000 hashing rounds and unique cryptographically secure salts for passphrase-based cloud vaults.
- **Strict HTTPS / TLS 1.3** transport security for all external network endpoints.
- **Cleartext Traffic Disabled:** Cleartext HTTP traffic is blocked via network security configurations (`android:usesCleartextTraffic="false"`).

---

## 5. Children's Privacy

Layer8Focus is designed for general audiences, professionals, and students. We do not knowingly collect personal identifiable information from children under 13 years of age (or under 16 in certain jurisdictions). If you become aware that a child has provided us with personal information, please notify us and we will promptly delete it.

---

## 6. International Compliance (GDPR & CCPA/CPRA)

If you reside in the European Economic Area (EEA), United Kingdom, or California:
- **Right to Access & Portability:** You can export all your session data and presets into portable JSON or password-protected archives (`.l8bak`) directly on your device.
- **Right to Erasure:** You can execute complete local and cloud deletion without requiring developer intervention.
- **No Sale of Personal Data:** We do not sell your personal data.

---

## 7. Updates to This Policy

We may update this Privacy Policy from time to time to reflect operational, legal, or regulatory updates. Any changes will be posted to this page with an updated "Last Updated" timestamp.

---

## 8. Contact Information

If you have questions, inquiries, or regulatory requests concerning this policy or our data security architecture, please contact:

**PEBCAK Consulting LLC**  
Attn: Privacy & Security Operations  
Email: [layer8focus@pebcakconsulting.com](mailto:layer8focus@pebcakconsulting.com)  
Website: [https://pebcak-consulting-llc.github.io](https://pebcak-consulting-llc.github.io)  
