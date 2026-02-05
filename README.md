# 가구 배치 시뮬레이터

Vue 3 + Vite + TresJS(Three.js) + Tailwind CSS 기반 가구 배치 시뮬레이터입니다.

## 기술 스택

- **프론트엔드**: Vue 3 (Composition API), Three.js, TresJS, Tailwind CSS
- **구성**: 왼쪽 가구 리스트 | 중앙 3D 캔버스 | 오른쪽 속성 패널
- **조작**: OrbitControls로 마우스 회전/줌

## 실행 방법

```bash
npm install
npm run dev
```

브라우저에서 http://localhost:5173/ 로 접속합니다.

## 기능

- **도면 (Step 2)**: 이미지 업로드 → 바닥 텍스처, 두 점 클릭 후 실제 거리(m) 입력으로 스케일링, 빨간 마커 표시.
- **가구 조작 (Step 3)**: 배치된 가구 클릭 시 **TransformControls**로 이동·회전. 오른쪽 패널에서 "이동"/"회전" 전환, "삭제" 버튼 또는 **Delete** 키로 제거. 빈 공간 클릭 시 선택 해제.

## 다음 단계 (Rule 기준)

- **Step 4**: Node.js 백엔드 및 레이아웃 저장/불러오기 API
