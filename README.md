# 🎮 Visual Brief Generator

> Game Community Content를 위한 AI 비주얼 브리프 생성 툴

텍스트 브리프를 입력하면 **Midjourney 프롬프트**, **무드보드 레퍼런스 방향**, **컬러 팔레트**, **디자이너 전달 노트**를 자동 생성합니다.
X(트위터), Instagram, Discord, YouTube 등 멀티플랫폼 콘텐츠 제작 워크플로우를 위해 만들었습니다.

---

## 데모

![Visual Brief Generator Screenshot](./screenshot.png)

---

## 왜 만들었나

게임 커뮤니티 콘텐츠를 제작할 때, 디자이너나 이미지 생성 AI에게 방향을 전달하는 과정에서 항상 병목이 생깁니다.

- "느낌 있게 해줘" → 디자이너에게 전달이 안 됨
- Midjourney 프롬프트를 매번 처음부터 작성 → 시간 낭비
- 플랫폼마다 다른 종횡비 / 레이아웃 가이드 → 누락 잦음

이 툴은 **기획자가 텍스트로 의도를 입력하면, 실무에 바로 쓸 수 있는 비주얼 방향서를 자동 생성**합니다.

---

## 기능

| 항목 | 설명 |
|------|------|
| **Midjourney 프롬프트** | 플랫폼 종횡비 포함한 완성형 프롬프트 (복사 버튼 포함) |
| **무드 키워드** | 비주얼 톤앤매너 요약 태그 |
| **컬러 팔레트** | HEX 코드 + 한국어 명칭 5종 |
| **레이아웃 제안** | 플랫폼별 구성 방향 텍스트 |
| **무드보드 레퍼런스** | 참고할 비주얼 방향 3가지 |
| **카피라이팅 방향** | 이미지와 함께 쓸 텍스트 톤 제안 |
| **디자이너 전달 노트** | 폰트, 여백, 강조 요소 등 실무 노트 |

---

## 지원 플랫폼

- X (Twitter) — 1200×675
- Instagram — 1080×1080
- Discord 배너 — 960×540
- YouTube 썸네일 — 1280×720
- LinkedIn — 1200×628

---

## 사용 방법

### 1. 로컬 실행

```bash
git clone https://github.com/YOUR_USERNAME/visual-brief-generator.git
cd visual-brief-generator

# 별도 설치 불필요 — 순수 HTML/JS
open index.html
```

### 2. API Key 입력

[Anthropic Console](https://console.anthropic.com/)에서 발급한 API Key를 툴 상단 입력창에 입력합니다.
키는 브라우저 로컬에서만 사용되며 어떤 서버에도 전송되지 않습니다.

### 3. 브리프 작성 & 생성

```
플랫폼: Instagram
콘텐츠 유형: 이벤트/챌린지
무드: 유머러스/플레이풀
컬러: 비비드/채도높음
브리프: 신규 시즌 오픈 이벤트. 해양 탐험 테마, 귀엽고 유머러스한 캐릭터 중심.
```

→ 비주얼 브리프 생성 버튼 클릭

---

## 기술 스택

- **Frontend**: Vanilla HTML / CSS / JavaScript (의존성 없음)
- **AI**: Anthropic Claude API (`claude-sonnet-4-20250514`)
- **Font**: Syne (display) + DM Sans (body) + DM Mono (code)

---

## 파일 구조

```
visual-brief-generator/
└── index.html      # 전체 앱 (단일 파일)
└── README.md
└── screenshot.png  # 데모 스크린샷
```

---

## 포트폴리오 맥락

이 툴은 게임 커뮤니티 매니저 / 콘텐츠 기획자 포지션 지원을 위해 만들었습니다.

- **생성형 AI 활용 실무 경험** 증명 (Midjourney 프롬프트 엔지니어링)
- **소셜 미디어 콘텐츠 제작 워크플로우** 이해 기반 설계
- 기획-디자인 간 커뮤니케이션 효율화 도구

---

## 라이선스

MIT
