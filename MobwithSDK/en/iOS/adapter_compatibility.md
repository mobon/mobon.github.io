# Adapter Compatibility <!-- {docsify-ignore} -->

This page provides version compatibility information for the MobWith mediation Adapters distributed via SPM.<br>
When you install an Adapter, compatible versions of the MobWith SDK and the mediation target SDK are installed with it.

## Adapter List <!-- {docsify-ignore} -->

| Adapter | Mediation Target SDK | Latest SPM Version |
|---|---|---|
| [MobWithAdFitAdapter](/iOS/adapter_compatibility?id=mobwithadfitadapter) | AdFit | 1.0.0 |
| [MobWithMolocoAdapter](/iOS/adapter_compatibility?id=mobwithmolocoadapter) | Moloco | 4.13.1 |
| [MobWithAdMobAdapter](/iOS/adapter_compatibility?id=mobwithadmobadapter) | AdMob | 12.14.1 |
| MobWithCaulyAdapter | Cauly | Coming soon |
| MobWithDTExchangeAdapter | DT Exchange | Coming soon |
| MobWithInMobiAdapter | InMobi | Coming soon |
| MobWithLevelPlayAdapter | LevelPlay | Coming soon |
| MobWithPangleAdapter | Pangle | Coming soon |
| MobWithBidMadAdapter | ADOP BidMad | Coming soon |
| MobWithAdPopcornAdapter | AdPopcorn | Coming soon |

?> Other Adapters will be added to SPM gradually. If you need an Adapter that is not yet available via SPM, please wait for SPM support, or install the SDK and Adapters with [CocoaPods](/iOS/installation_base?id=install-using-cocoapods) for the time being. If you need support urgently, please contact us.

## How to Read the Table <!-- {docsify-ignore} -->

| Item | Description |
|---|---|
| Stable version | The version used to develop and verify the Adapter. We recommend using this version. |
| Supported range | The range of versions that can be installed with the Adapter under SPM's Up to Next Minor rule. |

?> SPM Adapter versions consist of the first two digits (x.y) of the mediated SDK version plus the Adapter patch version (z). (e.g. Moloco SDK 4.13 → MobWithMolocoAdapter 4.13.1)<br>
If a patch version changes the minimum compatible MobWith SDK version, it is noted in the compatibility table below.<br>
MobWithAdFitAdapter will follow this rule from its next version. (1.0.0 was released before this rule was applied.)<br>
The [version rule](/iOS/installation_base?id=adapter-version-rule) for CocoaPods Adapters does not apply to SPM Adapters.

## MobWithAdFitAdapter

<div class="info-card">
  <div class="info-card-head">
    <p class="info-card-name"><span class="info-card-tag">SPM</span>AdFit Mediation Adapter</p>
    <span class="info-card-version">Latest 1.0.0</span>
  </div>
  <dl class="info-card-meta">
    <dt>SPM Package</dt><dd><code>https://github.com/mobon/MobWithAdFitAdapter_iOS</code></dd>
    <dt>Manual installation file</dt><dd><code>MobWithAdFitAdapter.xcframework.zip</code> (Releases, per version)</dd>
  </dl>
  <div class="info-card-links">
    <a class="info-card-main" href="https://github.com/mobon/MobWithAdFitAdapter_iOS/releases" target="_blank">Download from Releases</a>
    <a href="#/iOS/installation_base?id=install-using-swift-package-manager-spm">Install with SPM</a>
    <a href="#/iOS/installation_base?id=manual-installation">Install manually</a>
  </div>
</div>

| Adapter Version | Release Date | MobWith SDK | AdFit SDK | Minimum iOS |
|---|---|---|---|---|
| 1.0.0 | 2026-11-19 | Stable 1.3.39<br>Supported 1.3.39 or higher, below 1.4.0 | Stable 3.22.7<br>Supported 3.22.7 or higher, below 3.23.0 | 15.0 |

?> The last CocoaPods version is `3.21.24.1.3.34`. Later versions are distributed via SPM only.

## MobWithMolocoAdapter

<div class="info-card">
  <div class="info-card-head">
    <p class="info-card-name"><span class="info-card-tag">SPM</span>Moloco Mediation Adapter</p>
    <span class="info-card-version">Latest 4.13.1</span>
  </div>
  <dl class="info-card-meta">
    <dt>SPM Package</dt><dd><code>https://github.com/mobon/MobWithMolocoAdapter_iOS</code></dd>
    <dt>Manual installation file</dt><dd><code>MobWithMolocoAdapter.xcframework.zip</code> (Releases, per version)</dd>
  </dl>
  <div class="info-card-links">
    <a class="info-card-main" href="https://github.com/mobon/MobWithMolocoAdapter_iOS/releases" target="_blank">Download from Releases</a>
    <a href="#/iOS/installation_base?id=install-using-swift-package-manager-spm">Install with SPM</a>
    <a href="#/iOS/installation_base?id=manual-installation">Install manually</a>
  </div>
</div>

| Adapter Version | Release Date | MobWith SDK | Moloco SDK | Minimum iOS |
|---|---|---|---|---|
| 4.13.1 | 2026-12-21 | Stable 1.4.0<br>Supported 1.4.0 or higher, below 1.5.0 | Stable 4.13.1<br>Supported 4.13.1 or higher, below 4.14.0 | 15.0 |

?> To use the Moloco Adapter, set the Moloco AppKey with `setMolocoAppKey(_:)` when initializing the app. See [Mediation SDK Initialization](/iOS/installation_init?id=sdks-initialized-in-code).

## MobWithAdMobAdapter

<div class="info-card">
  <div class="info-card-head">
    <p class="info-card-name"><span class="info-card-tag">SPM</span>AdMob Mediation Adapter</p>
    <span class="info-card-version">Latest 12.14.1</span>
  </div>
  <dl class="info-card-meta">
    <dt>SPM Package</dt><dd><code>https://github.com/mobon/MobWithAdMobAdapter_iOS</code></dd>
    <dt>Manual installation file</dt><dd><code>MobWithAdMobAdapter.xcframework.zip</code> (Releases, per version)</dd>
  </dl>
  <div class="info-card-links">
    <a class="info-card-main" href="https://github.com/mobon/MobWithAdMobAdapter_iOS/releases" target="_blank">Download from Releases</a>
    <a href="#/iOS/installation_base?id=install-using-swift-package-manager-spm">Install with SPM</a>
    <a href="#/iOS/installation_base?id=manual-installation">Install manually</a>
  </div>
</div>

| Adapter Version | Release Date | MobWith SDK | Google Mobile Ads SDK | Minimum iOS |
|---|---|---|---|---|
| 12.14.1 | 2026-12-21 | Stable 1.4.0<br>Supported 1.4.0 or higher, below 1.5.0 | Stable 12.14.0<br>Supported 12.14.0 or higher, below 12.15.0 | 15.0 |

?> To use the AdMob Adapter, set the AdMob Application ID in your app's `Info.plist`. See [SDKs that require Info.plist settings](/iOS/installation_init?id=sdks-that-require-infoplist-settings).
