# History <!-- {docsify-ignore} -->

This page lists the version history of Android SDK 1.1.x. For 1.0.x, see [History (1.0.x)](/Android/history_1_0.md).

### 1.1.1 <span class="release-date">2026-12-15</span><span class="release-badge">Latest</span> <!-- {docsify-ignore} -->

- Separated the Google ad adapters (`MobwithGoogleAdapter`, `MobwithGoogleAdapterNextGen`) to support the Google SDK NextGen.
  - To serve Google ads, you must add the adapter that matches the Google ad SDK you use. For details, see the [Migration Guide](/Android/migration-guide.md).
- When using NextGen, an exclude setting for the Google ad artifacts is required.
