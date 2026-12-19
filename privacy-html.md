---
layout: page
title: Privacy Policies - PEBCAK Consulting LLC
permalink: /privacy.html
---

# PEBCAK Consulting LLC: Application Privacy Policies

PEBCAK Consulting LLC engineers local-first, privacy-respecting applications and games for Apple (iOS, iPadOS, watchOS, macOS, visionOS) and Android / Wear OS. Select an application below for its full privacy disclosure:

- **[Layer8Focus (`com.pebcakconsulting.layer8focus`) - Privacy Policy]({{ "/privacy/" | relative_url }})**
- **[Mepp: Mise en Place (`com.pebcakconsulting.mepp`) - Privacy Policy]({{ "/mepp/privacy/" | relative_url }})**
- **[PEBCAK Puzzles (`com.pebcakconsulting.pebcakpuzzles`) - Privacy Policy]({{ "/pebcak-puzzles/privacy/" | relative_url }})**
- **[Radical Rush (`com.pebcakconsulting.radicalrush`) - Privacy Policy]({{ "/radical-rush/privacy/" | relative_url }})**
- **[Wicked P.I. (`com.pebcakconsulting.wickedpi`) - Privacy Policy]({{ "/wickedpi/privacy/" | relative_url }})**
- **[Farm Friends: Overworld Rescue (`com.pebcakconsulting.farmfriends`) - COPPA Kids Privacy Policy]({{ "/farmfriends/privacy/" | relative_url }})**

---

## Advertising & Privacy Architecture Summary

- **Zero Custom Backend Servers:** All PEBCAK Consulting LLC apps store user progress and vaults locally on your device (with optional encrypted user cloud backups or native Apple Game Center / Google Play Games sync).
- **General-Audience Apps (`Layer8Focus`, `Mepp`):** On `Layer8Focus` (`v1.1.6+` iOS / `v1.1.4+` Android) and `Mepp` (`v1.5.1+`), free-tier ads are served by **Unity LevelPlay (Unity Ads and ironSource Ads)** with a dormant **Google AdMob** mediated adapter bundled for optional future fallback (earlier builds use Google AdMob with UMP), using delayed SDK initialization (`DELAY_APP_MEASUREMENT_INIT` / `GADDelayAppMeasurementInit`), in-app **Ad Privacy Choices** controls (GDPR/CCPA and UMP where applicable), zero iOS ATT cross-app tracking (`NSPrivacyTracking = false`), disclosures covering identifiers, coarse location, ad/usage telemetry, Android installed app-store checks, purchase-history signals, and diagnostics, and optional ad-free passes or lifetime Pro unlocks. Watch and widget companion targets never load ad SDKs.
- **General-Audience Games (`PEBCAK Puzzles`, `Wicked P.I.`):** Intended for ages `13+` on Google Play. On `PEBCAK Puzzles v2.3.0+` and `Wicked P.I. v5.0.0+` builds, free-tier ads are served by **Unity LevelPlay (Unity Ads and ironSource Ads)** with a dormant **Google AdMob** mediated adapter bundled for optional future fallback (earlier builds use Google AdMob with UMP), zero iOS ATT cross-app tracking (`NSPrivacyTracking = false`), in-app **Ad Privacy Choices** (GDPR/CCPA), and disclosures covering identifiers, coarse location, ad/usage telemetry, Android installed app-store checks, purchase-history signals, and diagnostics.
- **General-Audience Arcade Game (`Radical Rush`):** Intended for ages `13+` on Google Play, retaining a first-launch Neutral Age Screen as a safeguard prior to SDK initialization so players who indicate they are under 13 receive strictly local-only saves and parent-gated purchases (skipping third-party ad SDK initialization on Unity LevelPlay `v2.0.1+` builds, and using child-directed, non-personalized, `G`-rated contextual ads on earlier AdMob builds), while players aged 13+ receive **Unity LevelPlay (Unity Ads and ironSource Ads)** on `v2.0.1+` builds (or Google AdMob on earlier builds) with applicable privacy consent controls and disclosures covering identifiers, coarse location, ad/usage telemetry, Android installed app-store checks, purchase-history signals, and diagnostics.
- **COPPA Child-Directed Game (`Farm Friends: Overworld Rescue`):** On `v1.5.0+` builds, free-tier banners and optional parent-enabled rewarded videos are served by **Unity LevelPlay (Unity Ads)** configured for Apple Kids Category and Google Designed for Families (with a dormant Google AdMob mediated fallback; earlier builds use Google AdMob directly), locked before initialization to child-directed, non-personalized, `G`-rated contextual ads with `AD_ID` removed on Android and zero iOS ATT tracking.

---

**Contact:** [support@pebcakconsulting.com](mailto:support@pebcakconsulting.com) | [sonofagl1tch@pebcakconsulting.com](mailto:sonofagl1tch@pebcakconsulting.com)
