# Adapter Compatibility <!-- {docsify-ignore} -->

SPM으로 배포되는 MobWith 미디에이션 Adapter의 버전별 호환 정보를 안내합니다.<br>
Adapter를 설치하면 호환되는 MobWith SDK와 미디에이션 대상 SDK가 함께 설치됩니다.

## Adapter 목록 <!-- {docsify-ignore} -->

| Adapter | 미디에이션 대상 SDK | SPM 최신 버전 |
|---|---|---|
| [MobWithAdFitAdapter](/iOS/adapter_compatibility?id=mobwithadfitadapter) | AdFit | 1.0.0 |
| [MobWithMolocoAdapter](/iOS/adapter_compatibility?id=mobwithmolocoadapter) | Moloco | 4.13.1 |
| [MobWithAdMobAdapter](/iOS/adapter_compatibility?id=mobwithadmobadapter) | AdMob | 12.14.1 |
| MobWithCaulyAdapter | Cauly | 추가 예정 |
| MobWithDTExchangeAdapter | DT Exchange | 추가 예정 |
| MobWithInMobiAdapter | InMobi | 추가 예정 |
| MobWithLevelPlayAdapter | LevelPlay | 추가 예정 |
| MobWithPangleAdapter | Pangle | 추가 예정 |
| MobWithBidMadAdapter | ADOP BidMad | 추가 예정 |
| MobWithAdPopcornAdapter | AdPopcorn | 추가 예정 |

?> 나머지 Adapter는 SPM으로 순차 추가할 예정입니다. 아직 SPM으로 제공되지 않는 Adapter가 필요하다면 SPM 지원을 기다리거나, 당분간 [CocoaPods](/iOS/installation_base?id=cocoapods를-이용하여-설치)로 SDK와 Adapter를 설치해 주세요. 빠르게 지원이 필요한 경우 별도로 문의 바랍니다.

## 표 보는 방법 <!-- {docsify-ignore} -->

| 항목 | 설명 |
|---|---|
| 안정화 버전 | Adapter 개발과 검증에 사용한 버전입니다. 이 버전을 사용하는 것을 권장합니다. |
| 사용 가능 범위 | SPM의 Up to Next Minor 규칙에 따라 함께 설치될 수 있는 버전 범위입니다. |

?> SPM Adapter 버전은 미디에이션 대상 SDK 버전의 앞 두 자리(x.y)에 Adapter 패치 버전(z)을 붙여 표기합니다. (예: Moloco SDK 4.13 → MobWithMolocoAdapter 4.13.1)<br>
패치 버전에서 호환되는 MobWith SDK 최소 버전이 바뀌면 아래 호환성 표에 안내합니다.<br>
MobWithAdFitAdapter는 다음 버전부터 이 규칙을 따릅니다. (1.0.0은 규칙 적용 전에 배포된 버전입니다)<br>
CocoaPods Adapter의 [버전 규칙](/iOS/installation_base?id=adapter-버전-규칙)은 SPM Adapter에 적용되지 않습니다.

## MobWithAdFitAdapter

<div class="info-card">
  <div class="info-card-head">
    <p class="info-card-name"><span class="info-card-tag">SPM</span>AdFit 미디에이션 Adapter</p>
    <span class="info-card-version">최신 1.0.0</span>
  </div>
  <dl class="info-card-meta">
    <dt>SPM Package</dt><dd><code>https://github.com/mobon/MobWithAdFitAdapter_iOS</code></dd>
    <dt>수동 설치 파일</dt><dd><code>MobWithAdFitAdapter.xcframework.zip</code> (버전별 Releases)</dd>
  </dl>
  <div class="info-card-links">
    <a class="info-card-main" href="https://github.com/mobon/MobWithAdFitAdapter_iOS/releases" target="_blank">Releases에서 다운로드</a>
    <a href="#/iOS/installation_base?id=spm을-이용하여-설치">SPM 설치 방법</a>
    <a href="#/iOS/installation_base?id=수동-설치">수동 설치 방법</a>
  </div>
</div>

| Adapter 버전 | 배포일 | MobWith SDK | AdFit SDK | 최소 iOS |
|---|---|---|---|---|
| 1.0.0 | 2026-11-19 | 안정화 1.3.39<br>사용 가능 1.3.39 이상 1.4.0 미만 | 안정화 3.22.7<br>사용 가능 3.22.7 이상 3.23.0 미만 | 15.0 |

?> CocoaPods 버전은 `3.21.24.1.3.34`가 마지막입니다. 이후 버전은 SPM으로만 배포됩니다.

## MobWithMolocoAdapter

<div class="info-card">
  <div class="info-card-head">
    <p class="info-card-name"><span class="info-card-tag">SPM</span>Moloco 미디에이션 Adapter</p>
    <span class="info-card-version">최신 4.13.1</span>
  </div>
  <dl class="info-card-meta">
    <dt>SPM Package</dt><dd><code>https://github.com/mobon/MobWithMolocoAdapter_iOS</code></dd>
    <dt>수동 설치 파일</dt><dd><code>MobWithMolocoAdapter.xcframework.zip</code> (버전별 Releases)</dd>
  </dl>
  <div class="info-card-links">
    <a class="info-card-main" href="https://github.com/mobon/MobWithMolocoAdapter_iOS/releases" target="_blank">Releases에서 다운로드</a>
    <a href="#/iOS/installation_base?id=spm을-이용하여-설치">SPM 설치 방법</a>
    <a href="#/iOS/installation_base?id=수동-설치">수동 설치 방법</a>
  </div>
</div>

| Adapter 버전 | 배포일 | MobWith SDK | Moloco SDK | 최소 iOS |
|---|---|---|---|---|
| 4.13.1 | 2026-12-21 | 안정화 1.4.0<br>사용 가능 1.4.0 이상 1.5.0 미만 | 안정화 4.13.1<br>사용 가능 4.13.1 이상 4.14.0 미만 | 15.0 |

?> Moloco Adapter를 사용하려면 앱 초기화 시 `setMolocoAppKey(_:)`로 Moloco AppKey를 설정해야 합니다. [미디에이션 SDK 초기화](/iOS/installation_init?id=코드에서-초기화하는-sdk)를 참고 바랍니다.

## MobWithAdMobAdapter

<div class="info-card">
  <div class="info-card-head">
    <p class="info-card-name"><span class="info-card-tag">SPM</span>AdMob 미디에이션 Adapter</p>
    <span class="info-card-version">최신 12.14.1</span>
  </div>
  <dl class="info-card-meta">
    <dt>SPM Package</dt><dd><code>https://github.com/mobon/MobWithAdMobAdapter_iOS</code></dd>
    <dt>수동 설치 파일</dt><dd><code>MobWithAdMobAdapter.xcframework.zip</code> (버전별 Releases)</dd>
  </dl>
  <div class="info-card-links">
    <a class="info-card-main" href="https://github.com/mobon/MobWithAdMobAdapter_iOS/releases" target="_blank">Releases에서 다운로드</a>
    <a href="#/iOS/installation_base?id=spm을-이용하여-설치">SPM 설치 방법</a>
    <a href="#/iOS/installation_base?id=수동-설치">수동 설치 방법</a>
  </div>
</div>

| Adapter 버전 | 배포일 | MobWith SDK | Google Mobile Ads SDK | 최소 iOS |
|---|---|---|---|---|
| 12.14.1 | 2026-12-21 | 안정화 1.4.0<br>사용 가능 1.4.0 이상 1.5.0 미만 | 안정화 12.14.0<br>사용 가능 12.14.0 이상 12.15.0 미만 | 15.0 |

?> AdMob Adapter를 사용하려면 앱의 `Info.plist`에 AdMob Application ID를 설정해야 합니다. [Info.plist 설정이 필요한 SDK](/iOS/installation_init?id=infoplist-설정이-필요한-sdk)를 참고 바랍니다.
