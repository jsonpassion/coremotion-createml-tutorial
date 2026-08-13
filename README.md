# Core Motion × Create ML 액티비티 분류 튜토리얼

에어팟(AirPods)의 모션 센서 데이터를 수집해 Create ML로 학습하고,
Core ML로 실시간 추론해 3D 캐릭터로 보여주는 전체 파이프라인을 다루는 튜토리얼 웹 문서입니다.

실제 동작하는 iOS 앱 **CMHPClassifier**(CMHeadphoneMotionManager + Activity Classification)의
코드를 예제로 사용합니다.

## 다루는 내용

1. **Core Motion** — `CMHeadphoneMotionManager`, `userAcceleration` / `rotationRate` / `attitude`의 역할 구분
2. **학습 데이터 수집** — 라벨별 폴더 + CSV 구조, 경계 구간 트리밍
3. **Create ML 학습** — Activity Classification 템플릿, prediction window 결정 기준
4. **앱 통합** — 슬라이딩 윈도우, LSTM 상태(stateIn/stateOut) 계약, 스레딩 규칙
5. **결과 해석** — 신뢰도 문턱값으로 "모르겠음" 처리, attitude → SceneKit 캐릭터 렌더링
6. **흔한 실수 모음** — 데이터 레이스, 상태 되돌림 누락, 권한 누락 등

## 보기

`index.html` 하나로 구성된 정적 페이지입니다. 브라우저에서 바로 열거나,
GitHub Pages가 활성화되어 있다면 배포 URL에서 볼 수 있습니다.
