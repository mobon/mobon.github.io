# Migration Guide <!-- {docsify-ignore} -->

This page describes the changes required when updating to SDK 1.1.1 or later.

?> Starting with SDK 1.1.1, the Google ad adapter has been separated into its own library to support the Google SDK NextGen.<br>
To serve Google ads (AdMob / ADMANAGER), you must add the adapter that matches the Google ad SDK version used in your app.

## Summary of Changes

| Google ad SDK in use | Adapter to add |
|---|---|
| Existing Google SDK (`com.google.android.gms:play-services-ads:25.4.0`) | `MobwithGoogleAdapter:25.4.0.1` |
| NextGen (`com.google.android.libraries.ads.mobile.sdk:ads-mobile-sdk:1.6.0`) | `MobwithGoogleAdapterNextGen:1.6.0.1` |

!> Add **only one** of the adapters. The existing Google SDK and the NextGen SDK cannot be used together in one app.<br>
If no adapter is added, Google ads will not be served.

## Migration Steps

#### <span class="step-label">STEP 1</span>Update the MobWith SDK

Raise the MobWith SDK version in your app-level `build.gradle` to 1.1.1 or later.

```groovy
implementation 'io.github.mobon:mobwithSDK:1.1.4'
```

#### <span class="step-label">STEP 2</span>Add the Google ad adapter

Add the adapter that matches the Google ad SDK you use, together with the Google ad SDK, to your app-level `build.gradle`.

<!-- tabs:start -->

#### **Existing Google SDK**

```groovy
implementation 'io.github.mobon:mobwithGoogleAdapter:25.4.0.1'
implementation 'com.google.android.gms:play-services-ads:25.4.0'
```

#### **NextGen**

```groovy
implementation 'io.github.mobon:mobwithGoogleAdapterNextGen:1.6.0.1'
implementation 'com.google.android.libraries.ads.mobile.sdk:ads-mobile-sdk:1.6.0'
```

<!-- tabs:end -->

#### <span class="step-label">STEP 3</span>Exclude Google SDK artifacts (when using NextGen)

NextGen (`ads-mobile-sdk`) bundles the `com.google.android.gms.ads.*` classes itself.<br>
If the existing Google ad artifacts (such as `play-services-ads`) are also included, the build fails with a Duplicate class error.<br>
In particular, the `com.google.ads.mediation:*` mediation adapters pull in `play-services-ads` as a transitive dependency, so add the following code to your app-level `build.gradle` to exclude it.

```groovy
configurations.configureEach {
    exclude group: 'com.google.android.gms', module: 'play-services-ads'
    exclude group: 'com.google.android.gms', module: 'play-services-ads-api'
    exclude group: 'com.google.android.gms', module: 'play-services-ads-lite'
}
```

!> `play-services-ads-identifier` is a separate artifact used for the advertising ID (ADID), so **do not exclude it.**<br>
When you switch back to the existing Google SDK (`MobwithGoogleAdapter`), be sure to remove (or comment out) this code.

---

**Next Step** : Check the installation steps in [SDK Installation](/Android/installation.md).
