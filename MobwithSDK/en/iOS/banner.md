# Banner AD <!-- {docsify-ignore} -->

This page describes how to display a banner ad using MobWithAdView.

## Creating and Loading an Ad

Create a MobWithAdView, add it to the screen, and call `loadAd()` to request an ad.

```swift
let mobWithAdView = MobWithAdView.init(CGRect(x: 0, y: 100, width: 320, height: 50),
                                       type: .BANNER_320x50,
                                       bannerUnitId: "{Unit ID}")
self.view.addSubview(mobWithAdView)
mobWithAdView.loadAd()
```

## Banner Types and Sizes

| Type name | Size | Description |
|---|---|---|
| `.BANNER_320x50` | 320x50 | Displays a 320x50 banner. |
| `.BANNER_320x100` | 320x100 | Displays a 320x100 banner. |
| `.BANNER_300x250` | 300x250 | Displays a 300x250 banner. |

## Banner Size Setup

We recommend matching the size of the view that displays the ad to the size of the specified banner type, as shown below.

```swift
mobWithAdView = MobWithAdView.init(CGRect(x: 0, y: 100, width: 320, height: 50),
                                   type: .BANNER_320x50,
                                   bannerUnitId: "{Unit ID}")
```

?> If the view size differs from the banner type size, margins may appear.<br>
When `fillMode` is set, or when an AdFit Bizboard ad is displayed, the specified size may be used to the maximum regardless of the banner type.

### Display Options

| Property | Default | Description |
|---|---|---|
| `fillMode` | `false` | If set to `true`, the ad uses the specified size to the maximum. If the ratio of the actual ad differs from the ratio of the specified area, margins may appear in the remaining space, so we recommend matching the ratio where possible. |
| `fitToHeight` | `false` | If set to `true`, for some ad sources, the size is adjusted proportionally based on the height provided when creating the MobWithAdView. Margins may appear on the left and right depending on the parent View ratio. |
| `useCloseButton` | `false` | If set to `true`, a close button is displayed on the ad. When the close button is pressed, the `mobWithAdViewClose(_:)` callback is delivered, so we recommend handling it appropriately. |

```swift
mobWithAdView.fillMode = true
mobWithAdView.fitToHeight = true
mobWithAdView.useCloseButton = true
```

### AdFit Bizboard Margin Setting

Bizboard ads are implemented to allocate margins by default. If needed, set the margins as shown below before creating and loading the ad view.<br>
`import AdFitSDK` is required to use `BizBoardTemplate`. (See [SDK Initialization](/iOS/installation_init.md))

```swift
BizBoardTemplate.defaultEdgeInset = UIEdgeInsets.init(top: 0.0, left: 0.0, bottom: 0.0, right: 0.0)
```

## Ad Auto-Refresh

If you set the `interval` value, the banner ad is automatically refreshed at the set interval.

| Property | Default | Description |
|---|---|---|
| `interval` | `0` | Auto-refresh interval (seconds). It must be at least 60 seconds; if a value smaller than 60 is set, the ad refreshes every 60 seconds. Set it to 0 if you do not use auto-refresh. |

```swift
mobWithAdView.interval = 60
```

?> If a value is set in the admin page, that value takes precedence.

You can stop or restart auto-refresh with the following methods.

| Method | Description |
|---|---|
| `stop()` | Stops ad auto-refresh. |
| `restart()` | Restarts the stopped ad auto-refresh. |

```swift
mobWithAdView.stop()       // Stop ad auto-refresh
mobWithAdView.restart()    // Restart ad auto-refresh
```

## Enabling Reward Ads

?> Supported in SDK 1.3.32 or later.

When enabling the reward feature in an ad, you must configure the following values.<br>
Use the values assigned by the media platform for `mediaId` and `serviceId`. If values have already been provided, use them as received.

| Field | Description |
|---|---|
| `mediaId` | A unique identifier for the media platform or service. |
| `serviceId` | An identifier for the ad placement or service location within the media platform. It is a child value of `mediaId` and distinguishes multiple placements or locations within the same platform. |
| `userKey` | A value used to identify the user, such as a user ID. Set this to a unique value managed by the media platform. |

```swift
mobWithAdView.mediaId = "{Media ID}"
mobWithAdView.serviceId = "{Service ID}"
mobWithAdView.userKey = "{User Key}"
```

?> The reward feature does not apply to ads from external mediation SDKs, and the Affordance is not displayed on them.

### Customizing the Reward Affordance

?> Supported in SDK 1.3.34 or later.

You can change the size, position, colors, and other styles of the Affordance (the badge that shows whether the reward has been paid) displayed on reward ads.<br>
Create an `MWAffordanceConfiguration` and set it to `affordanceConfig`.

!> The Affordance is displayed only when `mediaId`, `serviceId`, and `userKey` above are set and **the feature is enabled on the admin page**.

```swift
let affordanceConfig = MWAffordanceConfiguration(
    size: 35,
    position: .bottomLeft,
    backgroundColor: .systemGreen,
    textColor: .white,
    rewardedIcon: UIImage(named: "{Reward icon}")
)

mobWithAdView.affordanceConfig = affordanceConfig
```

| Parameter | Type | Description |
|---|---|---|
| `size` | `CGFloat` | Size of the Affordance (pt). **(Required)** |
| `position` | `MWAffordancePosition?` | Display position. `.topLeft` / `.topRight` / `.bottomLeft` / `.bottomRight` |
| `font` | `UIFont?` | Text font. |
| `backgroundColor` | `UIColor?` | Background color. |
| `textColor` | `UIColor?` | Text color. |
| `rewardedIcon` | `UIImage?` | Reward-paid icon. |
| `padding` | `CGFloat?` | Padding around the Affordance. |

If you pass `nil` for any parameter other than `size`, the default value is used.<br>
If you set `affordanceConfig` to `nil`, the default Affordance settings are restored.

?> Changes are applied immediately to the ad currently being displayed.

## MobWithADViewDelegate

The callback events of MobWithAdView are delivered via MobWithADViewDelegate.

| Callback | When it is called |
|---|---|
| `mobWithAdViewDidReceivedAd()` | When an ad is received successfully |
| `mobWithAdViewDidFailToReceiveAd()` | When an ad fails to be received |
| `mobWithAdViewClickedAd()` | When the ad is clicked |
| `mobWithAdViewClose(_ banner: MobWithAdView?)` | When the close button (`useCloseButton`) is used and the close button is pressed |
| `mobwithAdViewOpenInAppLanding(ad:params:)` | When an in-app landing ad is clicked (SDK 1.3.35 or later). See [In-App Landing](/iOS/banner?id=in-app-landing) |

```swift
class ViewController: UIViewController {
    .....
    let mobWithAdView = MobWithAdView.init(CGRect(x: 0, y: 100, width: 320, height: 50),
                                           type: .BANNER_320x50,
                                           bannerUnitId: "{Unit ID}")
    mobWithAdView.adDelegate = self
    .....
}

extension ViewController: MobWithADViewDelegate {

    func mobWithAdViewDidReceivedAd() {
        // Ad received successfully
        print(#function)
    }

    func mobWithAdViewDidFailToReceiveAd() {
        // Ad reception failed
        print(#function)
    }

    func mobWithAdViewClickedAd() {
        // Ad clicked
        print(#function)
    }

    func mobWithAdViewClose(_ banner: MobWithAdView?) {
        // Close button pressed
        print(#function)
    }

    func mobwithAdViewOpenInAppLanding(ad: AnyObject, params: Dictionary<String, String>) {
        // In-app landing ad clicked (SDK 1.3.35 or later)
        print(#function)
    }
}
```

## In-App Landing

?> Supported in SDK 1.3.35 or later.

When an ad is clicked, you can display the landing screen inside your app instead of an external browser. In-app landing is available after consultation with MobWith.<br>
When an ad configured for in-app landing is clicked, the SDK does not open the landing page and instead delivers the `mobwithAdViewOpenInAppLanding(ad:params:)` callback. Your app displays the landing screen itself using the received values.

!> If you use in-app landing, you **must implement** `mobwithAdViewOpenInAppLanding(ad:params:)`. If it is not implemented, no landing screen is displayed when the ad is clicked.

```swift
extension ViewController: MobWithADViewDelegate {

    func mobwithAdViewOpenInAppLanding(ad: AnyObject, params: Dictionary<String, String>) {
        // Display the in-app landing screen using the params values
    }
}
```

| Parameter | Type | Description |
|---|---|---|
| `ad` | `AnyObject` | The ad object that triggered the callback. Use it to identify which ad the callback came from when you receive callbacks from multiple ads. See the table below for the object passed. |
| `params` | `Dictionary<String, String>` | The query parameters of the landing URL. For the keys and values passed, refer to the agreed specifications. |

The callback with the same name is available in the following delegates.

| Delegate | Ad Format | Object passed as `ad` |
|---|---|---|
| [MobWithADViewDelegate](/iOS/banner?id=mobwithadviewdelegate) | Banner AD, Native AD | `MobWithAdView`, `MMNativeAdView` |
| [MobWithInterstitialAdDelegate](/iOS/interstitailAd?id=mobwithinterstitialaddelegate) | Interstitial AD | `MobWithInterstitialAd` |
| [MobWithRewardAdDelegate](/iOS/rewardAd?id=mobwithrewardaddelegate) | Reward AD | `MobWithRewardAd` |
| [MMHybridBannerBridgeDelegate](/iOS/HybridBannerBridge?id=mmhybridbannerbridgedelegate) | HybridBannerBridge | `MMHybridBannerBridge` |

## Releasing the Ad View

When the MobWithAdView is no longer needed, release its ad resources as follows.

```swift
mobWithAdView?.clearAdViews()
mobWithAdView = nil
```
