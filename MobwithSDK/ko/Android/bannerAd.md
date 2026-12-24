# Banner AD <!-- {docsify-ignore} -->

MobwithBannerView를 이용하여 배너 광고를 표시하는 방법을 안내합니다.

## 배너 광고 뷰 정의

배너 광고의 컨테이너 역할을 하는 뷰를 레이아웃 XML 파일에 추가합니다.<br>
광고를 표시할 배너 컨테이너(ViewGroup)는 FrameLayout 사용을 권장합니다.<br>
광고의 크기는 노출되는 광고에 따라 자동으로 조정되므로, 정상적인 표시를 위해 아래 가이드를 참고하여 레이아웃을 설정해 주세요.

```xml
....
<FrameLayout
  android:id="@+id/bannerContainer"
  android:layout_width="match_parent"
  android:layout_height="wrap_content"  (필요에 따라 원하는 높이값(dp)을 설정하여 사용하시기 바랍니다.)
  />
....
```

## 광고 로드 방법

배너 광고를 요청하려면 MobwithBannerView 설정이 필요합니다.<br>
각 광고 뷰에는 발급받은 UNIT_ID 값을 반드시 설정해야 합니다. 아래는 BannerView를 설정하고 광고를 요청하는 예시 코드입니다.

```java
FrameLayout bannerContainer = findViewById(R.id.bannerContainer);
// 각 광고 뷰 당 발급받은 UNIT_ID 값을 필수로 넣어주어야 합니다.
MobwithBannerView banner = new MobwithBannerView(this)
                                      .setBannerUnitId(YOUR_UNIT_ID);

// 배너뷰의 리스너를 등록합니다.
banner.setAdListener(new iBannerCallback() {
  @Override
  public void onLoadedAdInfo(boolean result, String errorcode) {
    if (result) {
       // 배너 광고 로딩 완료 시 호출
       bannerContainer.removeAllViews();
       // 광고를 띄우고자 하는 layout 에 배너뷰를 삽입합니다.
       bannerContainer.addView(banner);
    } else {
      // 배너 광고 노출 실패 시 호출 - setInterval()을 통해 자동 갱신을 설정했어도 실패한 경우 갱신되지 않음.
      banner.destroyAd();
      banner = null;
    }
  }

  @Override
  public void onAdClicked() {
      // 배너 광고 클릭 시 호출
  }

});

// 광고를 호출합니다.
banner.loadAd();
```

## 배너 광고 기능

| 메서드 | 설명 |
|---|---|
| `setBannerUnitId(String unitId)` | 발급받은 UnitId 설정 |
| `loadAd()` | 광고 요청 |
| `showNextAd()` | 다음 광고 요청 |
| `setMobwithAdCategoryModel(MobwithAdCategoryModel categoryModel)` | 카테고리 타겟팅 광고 기능 |
| `setUserKey(String userKey)` | 발급받은 UserKey 설정 |
| `setServiceId(String serviceId)` | 발급받은 ServiceId 설정 |
| `setMediaId(String mediaId)` | 발급받은 MediaId 설정 |
| `setAffordanceStyle(AffordanceStyle style)` | 리워드 Affordance 스타일 설정 (SDK 1.0.111 이상) |
| `setInterval(int interval)` | 광고 새로고침 (파라미터는 초 단위) |
| `restart()` | 광고 새로고침 재시작 |
| `stop()` | 광고 새로고침 중단 |
| `destroyAd()` | 광고 리소스 해제 |
| `getMediationAdapter()` | 노출된 광고가 외부 SDK(미디에이션) 광고인지 여부 반환. `onLoadedAdInfo(boolean result, String errorcode)`의 `result`가 `true`일 때 사용해 주세요. (SDK 1.0.114 이상) |
| `setUseHouseBanner(boolean isUse)` | 하우스 배너 사용 여부 |
| `MobwithSDK.getInstance().setFullScreenMode(boolean isUse)` | 직광고 풀스크린 사이즈 기능 사용 여부 |
| `setAdScale(int heightDp)` | Script 광고 높이 조정 기능 |
| `setCloseBtn(MobwithBannerView.OnCloseListener listener)` | 닫기 버튼 표시 및 닫기 리스너 설정 |

## 인앱 랜딩 콜백

인앱 랜딩 광고를 클릭하면 SDK가 브라우저를 실행하지 않고 `onInAppLanding()`으로 랜딩 정보를 전달합니다. 앱에서 전달받은 정보로 직접 화면을 이동하려는 경우 `iBannerCallback`에 구현합니다. (SDK 1.0.112 이상)

```java
...
@Override
public void onInAppLanding(Map<String, String> inAppLandingData) {
    // 인앱 랜딩 정보 전달 - 앱에서 직접 화면 이동 처리
}
...
```

?> `onInAppLanding()`은 기본 구현이 제공되므로 구현하지 않아도 컴파일 오류가 발생하지 않습니다. 인앱 랜딩 광고를 사용하는 경우에는 구현이 필요합니다.

## 광고 새로고침

`setInterval()`을 사용하면 배너 광고를 일정 시간 간격으로 자동 갱신할 수 있습니다.

```java
...
bannerView.setInterval(60); //60초마다 자동 갱신
...
```

| 항목 | 내용 |
|---|---|
| 단위 | 초(Second) |
| 최솟값 | 60초 (60초보다 작은 값을 입력하면 자동으로 60초로 적용) |
| 기본값 | 0 (0으로 설정하면 자동 갱신 비활성화) |

?> 서버에 새로고침 간격이 설정되어 있으면 `setInterval()`로 설정한 값보다 우선 적용됩니다.<br>
이 경우 `setInterval()`을 0으로 설정했더라도 서버 설정에 따라 자동 갱신이 동작할 수 있으며, 서버 설정 값이 0이 아니면 최소 60초가 적용됩니다.

?> 설정 후 최초 1회 광고를 로드해야 자동 갱신이 정상적으로 동작합니다.

아래 두 함수를 통해 광고 자동 갱신을 정지하거나 다시 시작할 수 있습니다.<br>
기본적으로는 뷰 내부에서 자동 갱신 여부를 관리하지만, 필요에 따라 명시적으로 제어할 때 사용할 수 있습니다.

```java
...
bannerView.restart(); //광고 자동 갱신 다시 시작
...
bannerView.stop(); //광고 자동 갱신 정지
...
```

?> `setInterval()`을 0으로 설정한 경우에는 자동 갱신이 비활성화되므로 정지/재시작 기능이 동작하지 않습니다.<br>
정지/재시작 함수를 정상적으로 사용하려면 `setInterval()`로 갱신 주기를 설정한 후 광고를 최초 1회 로드해야 합니다.

!> `setInterval()`로 자동 갱신을 설정하더라도, 광고 수신에 실패하면 이후에는 자동 갱신이 동작하지 않을 수 있습니다.<br>
이 경우 `loadAd()`를 직접 다시 호출해야 광고를 정상적으로 다시 불러올 수 있습니다.

## 광고 리소스 해제

아래 함수를 호출하면 광고 객체를 초기화할 수 있습니다. 자동 갱신이 설정된 경우 해당 동작도 함께 중지됩니다.

```java
...
bannerView.destroyAd(); //더 이상 Banner 광고를 사용하지 않는 시점에 호출
...
```

!> Banner 광고를 더 이상 사용하지 않을 경우 **반드시 `destroyAd()` 함수를 호출**해 주셔야 합니다.

## 하우스 배너 기능

광고 로딩 중이거나 노출 가능한 광고가 없는 경우, 하우스 배너를 노출할 수 있습니다.<br>
`setUseHouseBanner()` 함수를 통해 하우스 배너 사용 여부를 설정할 수 있으며, 기본값은 `false`입니다.<br>
하우스 배너를 사용하는 경우에는 기존 예시와 달리, 광고 수신 이전에 생성된 배너 객체를 View에 먼저 추가해야 합니다.

?> 하우스 배너를 사용하는 경우에도 광고가 한 번이라도 노출되면 이후에는 하우스 배너가 표시되지 않습니다.

```java
  MobwithBannerView banner = new MobwithBannerView(this)
                                 .setBannerUnitId(YOUR_UNIT_ID)
  //하우스 배너 사용 설정, 기본값은 false 입니다.
  banner.setUseHouseBanner(true);

  // 광고를 띄우고자 하는 layout 에 배너뷰를 삽입합니다.
  banner_container.addView(banner);

  // 배너뷰의 리스너를 등록합니다.
  banner.setAdListener(new iBannerCallback() {
    @Override
    public void onLoadedAdInfo(boolean result, String errorcode) {
      if (result) {
         // 배너 광고 로딩 완료 시 호출
      } else {
         // 배너 광고 로딩 실패 시 호출
      }
    }

    @Override
    public void onAdClicked() {
      // 배너 광고 클릭 시 호출
    }

  });

  // 광고를 호출합니다.
  banner.loadAd();
```

## FullScreen 배너 사용

배너 직광고 사용 중 화면을 꽉 채우는 형태로 표시하고 싶을 때 사용할 수 있습니다.<br>
`MobwithSDK.getInstance().setFullScreenMode()` 함수를 통해 Full Screen 배너 사용 여부를 설정할 수 있으며, 기본값은 `false`입니다.

!> Full Screen Mode를 사용하려면 배너 광고가 포함될 **container view의 높이를 원하는 크기로 직접 설정**해야 합니다.

```java
MobwithSDK.getInstance().setFullScreenMode(true);
```

```xml
....
<FrameLayout
android:id="@+id/bannerContainer"
android:layout_width="match_parent"
android:layout_height="원하는 크기로 설정 (ex : 60dp)"
/>
....
```

## Script 광고 비율 조정 기능

Script형 배너 광고는 지정된 Container 크기에 맞춰 광고 크기가 자동으로 조절됩니다.

!> ContainerLayout의 **높이(dp)를 필수로 설정**해야 합니다.

```java
banner.setAdScale(80);  //80dp 높이에 맞춰 Script형 배너 광고의 높이가 설정됨.
```

## 배너 광고 닫기 기능

배너 광고 닫기 기능을 지원합니다. 해당 리스너를 등록하면 배너 좌측 상단에 닫기 버튼이 추가됩니다.

```java
banner.setCloseBtn(new MobwithBannerView.OnCloseListener() {
    @Override
    public void onAdClosed() {
        //광고 닫기 리스너
    }
});
```

## 리워드 배너 기능

리워드 배너 기능 사용 시 운영팀에서 발급받은 UserKey, ServiceId, MediaId를 반드시 설정해야 합니다.

!> UserKey, ServiceId, MediaId 중 **하나라도 누락되면 리워드가 지급되지 않습니다.**

| 파라미터 | 설명 |
|---|---|
| `userKey` | 사용자를 구분하는 고유 식별값 |
| `mediaId` | 매체(서비스)를 구분하는 고유 식별값 |
| `serviceId` | 매체 내에서 광고가 노출되는 위치·서비스를 구분하는 식별값 |

```java
banner.setUserKey("발급받은 UserKey");
banner.setServiceId("발급받은 ServiceId");
banner.setMediaId("발급받은 MediaId");
```

?> 외부 미디에이션 SDK 광고에는 리워드 기능이 적용되지 않으며, Affordance도 표시되지 않습니다.

### 리워드 콜백

?> SDK 1.0.112 이상에서 지원합니다.

리워드 Affordance가 리워드 지급 상태로 표시된 상태에서 배너 광고를 클릭하면 `onAdClicked()` 다음에 `onRewarded()`가 호출됩니다. `iBannerCallback`에 구현합니다.

```java
...
@Override
public void onRewarded() {
    // 리워드 지급 상태에서 광고 클릭 시 호출
}
...
```

?> `onRewarded()`는 기본 구현이 제공되므로 구현하지 않아도 컴파일 오류가 발생하지 않습니다.

### 리워드 Affordance 커스텀

?> SDK 1.0.111 이상에서 지원합니다.

리워드 배너에 표시되는 Affordance(리워드 지급 여부를 표시하는 뱃지)의 위치, 크기, 텍스트, 배경 색상, 지급 아이콘을 변경할 수 있습니다.<br>
`AffordanceStyle.builder()`로 스타일을 만든 뒤 `setAffordanceStyle()`로 설정합니다.

!> Affordance는 위의 UserKey, ServiceId, MediaId를 설정하고 **관리자 페이지에서 해당 기능을 활성화**한 경우에만 표시됩니다.

```java
banner.setAffordanceStyle(AffordanceStyle.builder()
        .position(AffordanceView.Position.BOTTOM_LEFT)
        .sizeDp(36f)
        .textSizeDp(12f)
        .textColor(Color.BLACK)
        .backgroundColor(Color.BLUE)
        .marginDp(8)
        .build());
```

| 메서드 | 설명 |
|---|---|
| `position(AffordanceView.Position position)` | 표시 위치 설정. `TOP_LEFT` / `TOP_RIGHT` / `BOTTOM_LEFT` / `BOTTOM_RIGHT` |
| `sizeDp(float sizeDp)` | Affordance 크기 설정 (dp) |
| `textSizeDp(float textSizeDp)` | 텍스트 크기 설정 (dp) |
| `textColor(int color)` | 텍스트 색상 설정 |
| `backgroundColor(int color)` | 배경 색상 설정 (리워드 지급 전/후 동일 적용) |
| `backgroundColor(int unrewardedColor, int rewardedColor)` | 리워드 지급 전/후 배경 색상을 각각 설정 |
| `checkedIcon(Drawable drawable)` | 리워드 지급 아이콘 변경 |
| `checkedIconResource(int resId)` | 리워드 지급 아이콘 변경 (리소스 ID) |
| `marginDp(int marginDp)` | Affordance와 광고 사이 간격 설정 (dp) |

`backgroundColor(int color)`는 리워드 지급 전/후에 같은 색상을 적용하고, `backgroundColor(int unrewardedColor, int rewardedColor)`는 지급 전/후 색상을 각각 적용합니다.<br>
메서드를 호출하지 않은 항목은 SDK 기본값이 적용됩니다.

?> 광고 로드 전후 모두 호출할 수 있으며, 이미 표시 중인 Affordance에는 즉시 반영됩니다.<br>
설정은 해당 배너뷰에만 적용되며, `null`을 전달하면 SDK 기본값으로 돌아갑니다.


### 외부 SDK(미디에이션) 광고 여부 반환
?> SDK 1.0.114 이상에서 지원합니다.

송출 된 광고가 외부 SDK(미디에이션) 광고인지 여부 반환
```java
getMediationAdapter() //true : 외부 SDK(미디에이션) 광고, false : Json 광고
```

!>주의사항 : onLoadedAdInfo(boolean result, String errorcode)의 `result`가 `true`일 때 호출해 주세요.