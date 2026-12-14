# 🌴 3초 픽앤고 (pickNgo) — AI 기반 UI/UX 디자인 시안

> **세미나 A: AI 기반 UI/UX 디자인 시안 제작 (`mission_02_4_1`)**
>
> 기획 의도를 생성형 AI와 Figma 프로토타입으로 구체화한 여행 추천 웹 서비스 UI/UX 시안 패키지입니다.

![3초 픽앤고 전환 연출](figma/pick_a_card.gif)

---

## 🔗 Figma 프로토타입 & 디자인 링크

* **🎬 프로토타입 바로 체험하기 (클릭 & GIF 전환 작동):**  
  [3초 픽앤고(pickNgo) 프로토타입 실행하기](https://www.figma.com/proto/UA6os3Gue5k06uDDam9ZKk/3%EC%B4%88-%ED%94%BD%EC%95%A4%EA%B3%A0-pickNgo--%ED%94%84%EB%A1%9C%ED%86%A0%ED%83%80%EC%9E%85?node-id=0-1&t=W9vklqPeeTbpo6O5-1)
* **🎨 Figma 디자인 파일 보기 (화면 흐름 & Hotspot 확인):**  
  [3초 픽앤고(pickNgo) Figma 파일 열기](https://www.figma.com/design/UA6os3Gue5k06uDDam9ZKk/3%EC%B4%88-%ED%94%BD%EC%95%A4%EA%B3%A0-pickNgo--%ED%94%84%EB%A1%9C%ED%86%A0%ED%83%80%EC%9E%85?node-id=0-1&t=W9vklqPeeTbpo6O5-1)

---

## 🛠️ 사용한 AI 및 디자인 도구

* **메인 이미지 생성:** Google Flow (Nano Banana / Nano Banana 2) — 참조 이미지 기반 일관성 유지 및 UI 텍스트 생성
* **비교/초안 이미지 생성:** ChatGPT (DALL-E / 이미지 생성) — 초안 레이아웃 및 스타일 비교
* **전환 연출용 GIF 생성:** 생성형 AI 애니메이션 도구 (기존 3장 카드 이미지 기반 2.5초 선택 애니메이션)
* **이미지 후가공:** Cleanup.pictures (AI 워터마크 제거 및 시장 사진 속 뭉개진 한글 간판 보정)
* **프로토타입 제작:** Figma (16:9 데스크탑 웹 화면 연결, Hotspot 및 After delay 자동 전환 설정)
* **작업 로그 작성:** Notion (PDF 내보내기)

---

## 🧭 화면 구성 및 사용자 흐름 (16:9 데스크탑 웹)

1. **화면 1 (`ui/화면1_메인.png`)**: `누구랑 / 얼마나 / 어떻게` 3줄 취향 선택 및 `AI Choice 3-Second Pick!` 버튼 클릭
2. **전환 연출 (`figma/pick_a_card.gif`, 2.5초 자동 이동)**: 가운데 카드(맛집)를 손가락으로 선택하는 애니메이션 재생 후 `After delay(2500ms)`로 자동 전환
3. **화면 2 (`ui/화면2_목록.png`)**: 상단 `국내/해외 · 이동 시간 · 예산` 필터 바 + 추천 여행지 3곳 카드 (`Busan Food`의 `View Details` 클릭)
4. **화면 3 (`ui/화면3_상세.png`)**: `Busan Food Tour` 상세 일정 타임라인, 지도 미리보기, `Go Now!` 및 `< Back` 뒤로가기 연결

---

## 📁 저장소 폴더 구조

```text
mission_02_4_1/
├── README.md                  # 프로젝트 소개, Figma 보기 링크, 사용한 도구 명시
├── 작업로그.md                # 프롬프트 최적화(초안 → 수정 → 최종) 및 후가공 기록
├── 코랩 세션 리포트.md        # 조원들과 진행한 코랩 세션 리포트
├── ui/
│   ├── 화면1_메인.png         # 취향 선택 메인 화면 (후가공 완료)
│   ├── 화면2_목록.png         # 추천 여행지 목록 & 필터 화면 (후가공 완료)
│   ├── 화면3_상세.png         # Busan Food Tour 상세 화면 (후가공 완료)
│   ├── scene02_img_v1.png     # 기존 3장 카드 선택 이미지 (참조 이미지 & GIF 원본)
│   └── pick_a_card.gif        # 카드 선택 전환 애니메이션 (UI 에셋 사본)
└── figma/
    ├── 화면흐름_Hotspot.png   # Figma 프로토타입 화면 흐름 및 클릭 영역 캡처
    └── pick_a_card.gif        # 화면 1 → 2 전환용 카드 선택 애니메이션
```