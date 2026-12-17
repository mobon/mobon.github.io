# Getting Started <!-- {docsify-ignore} -->

MobWith SDK를 Android 앱에 연동하기 위한 지원 환경, 최신 버전, 연동 순서를 안내합니다.

## 지원 환경

| 항목 | 요구 사항 |
|---|---|
| Minimum SDK Version | Android 24 |
| Compile SDK Version | Android 34 |
| Build Tool | Android Studio |
| AndroidX | 사용 권장 |

## 최신 버전

| 구분 | 최신 버전 | 설치 방법 |
|---|---|---|
| 1.1.x | 1.1.1 | [SDK Installation](/Android/installation.md) |
| 1.0.x | 1.0.127 | [SDK Installation (1.0.x)](/Android/installation_1_0.md) |

!> SDK 1.1.1부터 구글 광고 Adapter가 분리되었습니다. 1.0.x에서 1.1.x로 업데이트하는 경우 [Migration Guide](/Android/migration-guide.md)를 확인해 주세요.

버전별 변경 내역은 [History (1.1.x)](/Android/history.md), [History (1.0.x)](/Android/history_1_0.md)를 참고 바랍니다.

## 지면번호 / App Key

외부 미디에이션 SDK 사용에 필요한 App Key 및 지면번호는 별도로 안내된 값을 이용하시면 됩니다.

!> 일부 App Key와 지면번호는 앱의 Bundle ID 등에 영향을 받을 수 있으니 주의 바랍니다.

## 연동 순서

<div class="doc-flow">
  <div class="doc-flow-step"><span class="doc-flow-num">1</span><div><p class="doc-flow-title">SDK 설치</p><p class="doc-flow-desc">Gradle 설정, 권한 설정, 미디에이션 SDK 추가</p></div></div>
  <div class="doc-flow-step"><span class="doc-flow-num">2</span><div><p class="doc-flow-title">광고 구현</p><p class="doc-flow-desc">광고 유형별 구현</p></div></div>
</div>

---

**다음 단계** : [SDK Installation](/Android/installation.md)에서 SDK를 설치합니다. (1.0.x는 [SDK Installation (1.0.x)](/Android/installation_1_0.md))
