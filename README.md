# 자유의 여신상 — 카메라 Pop-out 3D

## 필요한 파일

```text
statue-liberty-popout-3d/
├── index.html
├── README.md
├── liberty-phone-background.png
└── statue_of_liberty_1.glb
```

## 실행 및 게시

1. 기존 이미지와 GLB는 유지하고 index.html과 README.md를 교체합니다.
2. GitHub Settings → Pages → Deploy from a branch → main / (root)를 확인합니다.
3. https://imm-content.github.io/statue-liberty-popout-3d/ 에 접속합니다.
4. [카메라 켜기]를 누르고 권한을 허용합니다.
5. [위치 배치]를 누른 후 원하는 화면 위치를 터치합니다.
6. 한 손가락으로 이동하고 두 손가락으로 회전·확대·축소합니다. 버튼과 슬라이더로도 조작할 수 있습니다.
7. [카메라 끄기]로 종료합니다.

## 카메라 호환성 개선

- 모바일: 후면 카메라 필수 요청 → 후면 카메라 우선 요청 → 확인 가능한 후면 카메라 ID → 기본 카메라 순으로 실패 시 재시도합니다.
- PC·노트북: 기본 카메라를 사용합니다.
- 후면 카메라가 열리지 않으면 기본 카메라(전면 포함)가 실행될 수 있습니다.
- 권한 거부 시 반복 요청하지 않고 안내합니다. 실패한 스트림은 해제합니다.
- 오류 이름을 화면에 표시하며 개발자 콘솔에 시도별 오류를 기록합니다.

## Galaxy A36 5G에서 실패할 경우

- Chrome에서 HTTPS 게시 주소를 직접 열고 사이트 카메라 권한을 허용합니다.
- Android 설정 → 앱 → Chrome → 권한 → 카메라를 확인합니다.
- 다른 카메라 사용 앱과 탭을 종료한 뒤 다시 실행합니다.
- 변경된 페이지가 반영되지 않으면 새로고침하거나 새 탭에서 접속합니다.
- 실패 시 화면의 오류 이름(NotAllowedError, NotReadableError 등)을 확인합니다.

## 기술적 범위

- 카메라 영상 위에 스마트폰 배경 PNG와 자유의 여신상 GLB를 합성합니다. Three.js를 사용합니다.
- 실제 공간을 추적하여 고정하는 WebXR AR은 아닙니다.
- 배경 이미지에 자유의 여신상이 없어야 중복되지 않습니다.
- 초기 모델 방향·높이·좌표는 index.html의 yaw, modelHeight, modelX, modelY로 조절합니다.
- 인터넷 연결 및 카메라 권한이 필요합니다.
- Galaxy A36 5G, Wide5 및 노트북 실기기 검증은 배포 후 필요합니다.
