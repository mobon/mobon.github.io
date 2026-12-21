# Reward AD <!-- {docsify-ignore} -->

This page describes how to use reward ads that provide a reward to users who watch an ad, using MobwithRewardVideoDialog.

## How to Load Ads

Reward ads work by calling `show()` at the desired time after `load()` has completed successfully.

```java
// We recommend passing an Activity when creating the ad object.
MobwithRewardVideoDialog rewardVideoDialog = new MobwithRewardVideoDialog(activity)     // You must pass the Activity context.
                .setUnitId("YOUR_UNIT_ID")  // Set the issued ad UnitId
                .build();

// Use iRewardAdsCallback as the Listener to receive callbacks.
rewardVideoDialog.setAdListener(new iRewardAdsCallback() {
  @Override
  public void onLoadedAdInfo(boolean result, String errorStr) {
      if (result) {
          // Ad loaded successfully
          Toast.makeText(MainActivity.this, "Ad load success (REWARD)", Toast.LENGTH_SHORT).show();
      } else {
          // Ad load failed
          Toast.makeText(MainActivity.this, "Ad load failed (REWARD)", Toast.LENGTH_SHORT).show();
      }
  }

  @Override
  public void onAdClicked() {
    // When the ad is clicked
  }

  @Override
  public void onOpened() {
    // When the loaded ad is displayed on screen
  }

  @Override
  public void onFailOpened() {
    // When the loaded ad fails to display on screen.
  }

  @Override
  public void onClosed() {
        // When the ad window is closed
  }

  @Override
  public void onSkip() {
    // When the ad is skipped without watching it to the end
  }

  @Override
  public void onReward() {
    // When the reward condition for each ad is met
  }
});

// You must load the ad before calling show().
rewardVideoDialog.load();
```

## Showing Ads

```java
// When result is success in onLoadedAdInfo
// You can check whether a loaded ad exists via the isLoaded() function.
if (rewardVideoDialog.isLoaded()) {
    rewardVideoDialog.show();
}
```

## Reward Ad Features

| Method | Description |
|---|---|
| `setUnitId(String unitId)` | Set the issued UnitId |
| `load()` | Request an ad |
| `isLoaded()` | Whether the ad request succeeded |
| `show()` | Show the ad |
| `setMobwithAdCategoryModel(MobwithAdCategoryModel categoryModel)` | Category targeting ad feature |
| `getRewardTrigger()` | Returns the reward trigger type (SDK 1.1.2 or later). Call it after the ad is loaded. Returns one of `VIEW` (view-based), `CLICK` (click-based), or `UNKNOWN` from `MediationManager.RewardTrigger` |

## In-App Landing Callback

When an in-app landing ad is clicked, the SDK passes the landing information through `onInAppLanding()` instead of opening a browser. Implement it in `iRewardAdsCallback` if you want your app to handle the screen transition itself with the received information. (SDK 1.0.112 or later)

```java
...
@Override
public void onInAppLanding(Map<String, String> inAppLandingData) {
    // In-app landing information is delivered - handle the screen transition in your app
}
...
```

?> `onInAppLanding()` has a default implementation, so omitting it does not cause a compile error. Implement it if you use in-app landing ads.
