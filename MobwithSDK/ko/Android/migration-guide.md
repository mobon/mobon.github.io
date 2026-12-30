# Migration Guide <!-- {docsify-ignore} -->

SDK 1.1.1 이상으로 업데이트할 때 필요한 변경 사항을 안내합니다.

?> SDK 1.1.1부터 Google 광고 SDK의 NextGen 대응을 위해 구글 광고 Adapter가 별도 라이브러리로 분리되었습니다.<br>
구글 광고(AdMob / ADMANAGER)를 송출하려면 앱에서 사용하는 구글 광고 SDK 버전에 맞는 Adapter를 추가해야 합니다.

## 변경 사항 요약

| 사용 중인 구글 광고 SDK | 추가할 Adapter |
|---|---|
| 기존 구글 SDK (`com.google.android.gms:play-services-ads:25.4.0`) | `MobwithGoogleAdapter:25.4.0.1` |
| NextGen (`com.google.android.libraries.ads.mobile.sdk:ads-mobile-sdk:1.6.0`) | `MobwithGoogleAdapterNextGen:1.6.0.1` |

!> Adapter는 **둘 중 하나만** 추가해야 합니다. 구글의 기존 SDK와 NextGen SDK는 한 앱에 함께 사용할 수 없습니다.<br>
Adapter가 추가되지 않으면 구글 광고는 송출되지 않습니다.

## 마이그레이션 방법

#### <span class="step-label">STEP 1</span>MobWith SDK 업데이트

app 단위 `build.gradle`의 MobWith SDK 버전을 1.1.1 이상으로 올립니다.

```groovy
implementation 'io.github.mobon:mobwithSDK:1.1.4'
```

#### <span class="step-label">STEP 2</span>구글 광고 Adapter 추가

사용 중인 구글 광고 SDK에 맞는 Adapter와 구글 광고 SDK를 app 단위 `build.gradle`에 추가합니다.

<!-- tabs:start -->

#### **기존 구글 SDK**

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

#### <span class="step-label">STEP 3</span>구글 SDK 아티팩트 제외 (NextGen 사용 시)

NextGen(`ads-mobile-sdk`)은 `com.google.android.gms.ads.*` 클래스를 자체적으로 포함하고 있습니다.<br>
기존 구글 광고 아티팩트(`play-services-ads` 등)가 함께 포함되면 Duplicate class 오류로 빌드가 실패합니다.<br>
특히 `com.google.ads.mediation:*` 미디에이션 Adapter들이 `play-services-ads`를 전이 의존성으로 가져오므로, app 단위 `build.gradle`에 아래 코드를 추가해 제외합니다.

```groovy
configurations.configureEach {
    exclude group: 'com.google.android.gms', module: 'play-services-ads'
    exclude group: 'com.google.android.gms', module: 'play-services-ads-api'
    exclude group: 'com.google.android.gms', module: 'play-services-ads-lite'
}
```

!> `play-services-ads-identifier`는 광고 ID(ADID)에 사용하는 별개의 아티팩트이므로 **제외하면 안 됩니다.**<br>
기존 구글 SDK(`MobwithGoogleAdapter`)로 되돌릴 때는 이 코드를 반드시 삭제(또는 주석 처리)해 주세요.

---

**다음 단계** : [SDK Installation](/Android/installation.md)에서 설치 방법을 확인합니다.
