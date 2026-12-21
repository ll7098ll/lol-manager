<div align="center">

![LoL Manager 2026 Banner](./docs/assets/banner.svg)

# LoL Manager 2026

**LCK 구단 운영 · 드래프트 · 밴픽 · 매치 엔진 기반 e스포츠 매니저 시뮬레이션 웹 게임**  
*Full-Simulation LCK Esports Club Management, Draft & Match Engine Web Game*

![React](https://img.shields.io/badge/React-19_TypeScript-3178C6?style=flat-square&logo=react&logoColor=61DAFB) ![Engine](https://img.shields.io/badge/Engine-BanPick_%26_Match_Sim-B45309?style=flat-square) ![State](https://img.shields.io/badge/State-Zustand_Local-7C2D12?style=flat-square) [![License: MIT](https://img.shields.io/badge/License-MIT-F59E0B?style=flat-square)](./LICENSE) [![Deploy](https://github.com/ll7098ll/lol-manager/actions/workflows/deploy-pages.yml/badge.svg)](https://github.com/ll7098ll/lol-manager/actions/workflows/deploy-pages.yml) [![Live Demo](https://img.shields.io/badge/Live_Demo-GitHub_Pages-F59E0B?style=flat-square&logo=githubpages&logoColor=white)](https://ll7098ll.github.io/lol-manager/)

[🌐 라이브 데모](https://ll7098ll.github.io/lol-manager/) · [✨ 핵심 기능](#-핵심-기능) · [🔄 아키텍처](#-아키텍처-및-워크플로) · [🚀 빠른 시작](#-빠른-시작) · [📁 프로젝트 구조](#-프로젝트-구조)

</div>

---

## ✨ 핵심 기능

<table>
  <tr>
    <td width="50%" valign="top">
      <img src="./docs/assets/icons/f1.svg" width="32" align="left" hspace="10" alt="LCK 구단 경영 &amp; 로스터 계약·육성" />
      <strong>LCK 구단 경영 & 로스터 계약·육성</strong><br/><br/>
      선수 능력치·컨디션·연봉·이적 시장을 관리하며 시즌 목표와 구단 재정을 전략적으로 운영합니다.
    </td>
    <td width="50%" valign="top">
      <img src="./docs/assets/icons/f2.svg" width="32" align="left" hspace="10" alt="심층 밴픽 전략 &amp; 챔피언 상성 시뮬레이터" />
      <strong>심층 밴픽 전략 & 챔피언 상성 시뮬레이터</strong><br/><br/>
      라인별 상성, 조합 시너지, 선수 숙련도를 반영하는 5:5 밴픽 페이즈로 경기 전 판세를 설계합니다.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <img src="./docs/assets/icons/f3.svg" width="32" align="left" hspace="10" alt="타임라인 기반 실시간 매치 시뮬레이션 엔진" />
      <strong>타임라인 기반 실시간 매치 시뮬레이션 엔진</strong><br/><br/>
      라인전, 오브젝트 교전, 한타 승률과 KDA·골드 격차 그래프를 실시간으로 중계하며 전술 오더를 내립니다.
    </td>
    <td width="50%" valign="top">
      <img src="./docs/assets/icons/f4.svg" width="32" align="left" hspace="10" alt="100% 브라우저 로컬 실행 &amp; 시즌 영속화" />
      <strong>100% 브라우저 로컬 실행 & 시즌 영속화</strong><br/><br/>
      서버 없이 GitHub Pages에서 즉시 플레이하며 다시즌 기록·플레이오프·우승 트로피를 로컬에 자동 저장합니다.
    </td>
  </tr>
</table>

---

## 🔄 아키텍처 및 워크플로

<div align="center">

![LoL Manager 2026 Architecture & Workflow](./docs/assets/architecture.svg)

</div>

---

## 📋 목차

- [🎯 프로젝트 소개](#-프로젝트-소개)
- [✨ 주요 기능](#-세부-게임-기능)
- [🚀 빠른 시작](#-빠른-시작)
- [📖 게임 가이드](#-게임-가이드)
- [🧩 시스템 설계 상세](#-시스템-설계-상세)
- [🔧 기술 스택](#-기술-스택)
- [📁 프로젝트 구조](#-프로젝트-구조)
- [⚙️ 게임 시스템 상세](#-게임-시스템-상세)
- [📱 모바일 지원](#-모바일-지원)
- [🤝 기여하기](#-기여하기)
- [📄 라이선스](#-라이선스)

---

## 🎯 프로젝트 소개

**LoL Manager 2026**은 실제 LCK(League of Legends Champions Korea) 프로 구단의 감독이 되어 팀을 운영하는 **풀 시뮬레이션 e스포츠 매니저 게임**입니다.

2026 시즌의 실제 LCK 10개 구단(T1, Gen.G, HLE, DK, KT 등)과 실명 선수 로스터를 기반으로, 선수 영입·방출, 훈련, 전술 설정, 밴픽 드래프트, 실시간 경기 시뮬레이션까지 — 구단 운영의 모든 것을 직접 경험할 수 있습니다.

> 🏆 **스프링 정규시즌 → 스프링 플레이오프 → MSI → 서머 정규시즌 → 서머 플레이오프 → Worlds**
> 
> 1년 풀 시즌 사이클을 완주하며 LCK 우승과 월드 챔피언을 향한 여정을 떠나보세요.

### 왜 LoL Manager인가?

| 특징 | 설명 |
|------|------|
| 🎮 **실제 데이터 기반** | 2026 시즌 실제 LCK 10개 구단 + 해외 7개 팀, 100명+ 실명 선수 |
| ⚔️ **심층 밴픽 시스템** | 130종+ 챔피언, 카운터/시너지/메타 티어/숙련도 시스템 |
| 📊 **고도화 매치 엔진** | 40분 분 단위 시뮬레이션, 킬/골드/오브젝트/바운티 추적 |
| 💰 **현실적 재정 모델** | 연봉, 샐러리 캡, 사치세, 티켓 수입, 스폰서 보너스 |
| 🧠 **전술 AI** | 상대 AI가 로스터에 맞는 전술을 자동 생성 |
| 📱 **모바일 최적화** | 반응형 UI로 모바일에서도 완벽한 플레이 경험 |

---

## 🎮 세부 게임 기능

### 🏢 구단 경영 (Office)
- **로스터 관리**: 5포지션(TOP/JG/MID/ADC/SUP) 선발 라인업 구성 및 교체
- **이적 시장**: FA 자유계약 선수 영입, 타팀 선수 바이아웃, 소속 선수 방출
- **연습생 육성**: 아카데미 시스템을 통한 신인 발굴 및 1군 승격
- **계약 갱신**: 만료 임박 선수의 재계약 협상 (연봉/기간/계약금)
- **코칭스태프**: 감독·전술코치·멘탈코치 3인 체제 영입/해고
- **이메일 시스템**: 구단 재정 보고서, 이적 제안, 시즌 공지 등 인게임 메일

### 🏋️ 훈련 시스템
- **개인 훈련**: 선수별 7가지 훈련 집중도 설정 (라인전/메카닉/매크로/팀파이트/시야/멘탈/밸런스)
- **선수 스탯**: 7개 핵심 능력치 (라인전·메카닉·매크로·팀파이트·샷콜링·멘탈·일관성)
- **컨디션 관리**: 에너지·사기·폼 상태에 따른 경기력 변동
- **대화 시스템**: 선수와의 격려/질책/출전 보장 대화로 사기 관리
- **플레이 스타일**: 선수별 공격적/수비적/밸런스 성향 설정

### ⚔️ 밴픽 드래프트 (Ban/Pick)
- **풀 드래프트 시뮬레이션**: 실제 LCK 밴픽 순서 완벽 재현 (B1-R1-R2-B2-B3-R3 → B4-R4-R5-B5)
- **130종+ 챔피언 풀**: 모든 포지션별 챔피언 숙련도 시스템
- **메타 분석**: 티어 1~3 메타 챔피언, 카운터 매치업, 시너지 조합
- **AI 자동 밴픽**: 상대 AI가 자체 로스터 분석 기반 지능형 밴픽 수행
- **라인 배치**: 드래프트 완료 후 챔피언-포지션 스왑 가능

### 🎮 실시간 경기 시뮬레이션
- **분 단위 시뮬레이션**: 40분간 라인전→중반→후반→바론→넥서스 5단계 진행
- **상세 전투 로그**: 솔로 킬, 갱킹, 역갱, 드래곤/바론 쟁탈, 팀파이트 등 실시간 중계
- **킬/골드 추적**: 실시간 골드 차이 그래프, 킬 히스토리, 오브젝트 스코어보드
- **바운티 시스템**: 연쇄 킬 현상금 및 셧다운 골드 역전 메커니즘
- **POG 선정**: 경기 종료 후 최우수 선수(Player of the Game) 자동 산출
- **BO3/BO5 시리즈**: 정규시즌 BO1, 플레이오프 BO3, 결승 BO5 자동 전환
- **드래프트 적응 보너스**: BO 시리즈에서 세트 간 적응력 보정

### 💰 재정 시스템
- **주간 수입 구조**:
  - 경기 상금: 승리 시 20,000 / 패배 시 3,000 (정규시즌 기준)
  - 티켓·굿즈 매출: 팬 수 × 0.01
  - 스폰서 보너스: 연승 시 증가, 연패 시 감소 (연승/연패 스트릭 반영)
- **주간 지출 구조**:
  - 선수단 주간 급여: 연봉 ÷ 24 (24주 분할)
  - 코칭스태프 급여: 연봉 ÷ 24
  - 사치세: 샐러리 캡(45억) 초과분 × 1.2배 추가 과세
- **밸런스 설계**: 승리 시 흑자, 패배 시 적자 — 연패가 지속되면 재정 위기

### 🏆 시즌 구조
- **스프링 정규시즌** (18주): LCK 10팀 리그
- **스프링 플레이오프** (6팀 더블 엘리미네이션)
- **MSI** (Mid-Season Invitational): LCK 상위 2팀 + 해외 6팀 국제 대항전
- **서머 정규시즌** (18주): 전적 초기화 재돌입
- **서머 플레이오프** (6팀 더블 엘리미네이션)
- **Worlds** (월드 챔피언십): 스위스 스테이지 → 8강 → 4강 → 결승
- **스토브 리그**: 시즌 종료 후 FA 이적 시장 개방

### 📚 아카이브 (역대 기록실)
- Worlds 2011~2025 역대 우승팀·MVP·로스터·개최지 기록
- MSI 2015~2025 역대 기록
- LCK 2019~2025 역대 우승 기록
- 선수 명예의 전당: Faker, Chovy, ShowMaker, Canyon, BeryL 등

---

## 🚀 빠른 시작

### 사전 요구사항

- [Node.js](https://nodejs.org/) v18.0.0 이상
- [npm](https://www.npmjs.com/) v9.0.0 이상 (Node.js와 함께 설치됨)

### 설치 및 실행

```bash
# 1. 레포지토리 클론
git clone https://github.com/ll7098ll/lol-manager.git
cd lol-manager

# 2. 의존성 설치
npm install

# 3. 개발 서버 실행
npm run dev
```

브라우저에서 `http://localhost:3000`으로 접속하면 게임이 시작됩니다.

### 빌드

```bash
# 프로덕션 빌드
npm run build

# 빌드 결과 미리보기
npm run preview

# 타입 체크
npm run lint
```

### 환경 변수 (선택사항)

`.env.example` 파일을 `.env`로 복사하여 설정할 수 있습니다:

```bash
cp .env.example .env
```

> **참고**: 환경 변수는 AI 기반 전술 추천 등 고급 기능에 사용되며, 기본 게임 플레이에는 필요하지 않습니다.

---

## 📖 게임 가이드

### 1단계: 구단 선택
게임 시작 시 LCK 10개 구단 중 하나를 선택합니다.

| 티어 | 구단 | 특징 |
|------|------|------|
| 🔴 S | **T1** 👑 | 최다 우승, 최고 예산, Faker 보유 |
| 🟡 S | **Gen.G** 🐯 | Chovy+Canyon 듀오, 높은 팬층 |
| 🟠 S | **HLE** 🦊 | Zeus+Kanavi 영입, 공격적 운영 |
| ⚫ A | **DK** 🛡️ | ShowMaker 중심, 균형 잡힌 로스터 |
| 🔵 A | **KT** ⚡ | BDD+Aiming, 안정적 운영 |
| 🟢 B | **DN SOOPers** 🟢 | 중위권 가성비 로스터 |
| 🟡 B | **BNK FearX** 🦊 | 젊은 유망주 라인업 |
| 🔴 B | **NS RedForce** 🍜 | Scout 영입, 반등 도전 |
| 🔵 C | **Kiwoom DRX** 🐉 | 저예산 도전, 육성형 |
| 🟢 C | **HANJIN BRION** 🚢 | 최저 예산, 하드 모드 |

### 2단계: 주간 루틴
```
📅 경기일 전 → 훈련 / 전술 설정 / 이적 시장 확인
⚔️ 경기일 → 밴픽 드래프트 → 실시간 매치 시뮬레이션 → 결과 확인
📊 경기 후 → 재정 보고서 확인 / 선수 컨디션 관리 / 다음 주 준비
```

### 3단계: 전술 설정
- **팀 포커스 역할**: 어느 포지션에 자원을 집중할지 결정
- **게임 템포**: 초반 스노우볼 / 밸런스 / 후반 스케일링
- **플레이 스타일**: 포크 / 팀파이트 / 스플릿 / 인게이지

### 4단계: 시즌 완주
18주 정규시즌을 거쳐 플레이오프에 진출하고, MSI와 Worlds까지 도전하세요!

---

## 🧩 시스템 설계 상세

### 상태 관리 아키텍처

```
┌─────────────────────────────────────────────┐
│                  Zustand Store              │
│                (useGameStore)               │
├──────────┬──────────┬──────────┬────────────┤
│ Common   │ Match    │ Finance  │ Training   │
│ Slice    │ Slice    │ Slice    │ Slice      │
│          │          │          │            │
│ - 시즌   │ - 경기   │ - 이적   │ - 훈련     │
│ - 날짜   │ - 브래킷 │ - 급여   │ - 스탯     │
│ - 이메일 │ - 시뮬   │ - 세금   │ - 컨디션   │
│ - 전술   │ - 결과   │ - 계약   │ - 에너지   │
│          │          │          │            │
│ Draft    │          │          │            │
│ Slice    │          │          │            │
│ - 밴픽   │          │          │            │
└──────────┴──────────┴──────────┴────────────┘
```

### 매치 엔진 파이프라인

```
선수 스탯 + 챔피언 숙련도 + 메타 티어
         ↓
    컨디션 보정 (에너지/사기/폼)
         ↓
  전술 보너스 (포커스/템포/스타일)
         ↓
   카운터/시너지 드래프트 보너스
         ↓
  ┌──────────────────────────────┐
  │   40분 분 단위 시뮬레이션    │
  │                              │
  │  분 1~14: 라인전 (솔킬/갱킹) │
  │  분 15~24: 중반 (타워/드래곤) │
  │  분 25~35: 후반 (바론/한타)   │
  │  분 36~40: 최종전 (넥서스)    │
  └──────────────────────────────┘
         ↓
  경기 결과 + 개인 스탯 + POG
```

---

## 🔧 기술 스택

### 코어 프레임워크

| 기술 | 버전 | 용도 |
|------|------|------|
| [React](https://react.dev/) | 19.x | UI 프레임워크 |
| [TypeScript](https://www.typescriptlang.org/) | 5.8 | 타입 안전성 |
| [Vite](https://vite.dev/) | 6.x | 빌드 도구 & 개발 서버 |

### 스타일링 & UI

| 기술 | 버전 | 용도 |
|------|------|------|
| [TailwindCSS](https://tailwindcss.com/) | 4.x | 유틸리티 퍼스트 CSS |
| [shadcn/ui](https://ui.shadcn.com/) | 4.x | 컴포넌트 라이브러리 |
| [Lucide React](https://lucide.dev/) | 0.546+ | 아이콘 시스템 |
| [Geist Font](https://vercel.com/font) | Variable | 타이포그래피 |

### 상태 & 로직

| 기술 | 버전 | 용도 |
|------|------|------|
| [Zustand](https://zustand.docs.pmnd.rs/) | 5.x | 글로벌 상태 관리 |
| [Recharts](https://recharts.org/) | 3.8+ | 골드/XP 실시간 차트 |
| [Motion](https://motion.dev/) | 12.x | 애니메이션 & 트랜지션 |

### 개발 도구

| 기술 | 용도 |
|------|------|
| ESBuild | 빌드 최적화 |
| Autoprefixer | CSS 호환성 |
| tw-animate-css | 애니메이션 유틸리티 |

---

## 📁 프로젝트 구조

```
lol-manager/
├── index.html                  # 엔트리 HTML
├── package.json                # 의존성 및 스크립트
├── vite.config.ts              # Vite 설정
├── tsconfig.json               # TypeScript 설정
├── components.json             # shadcn/ui 설정
├── netlify.toml                # Netlify 배포 설정
│
├── src/
│   ├── main.tsx                # React 앱 진입점
│   ├── App.tsx                 # 루트 컴포넌트 (라우팅)
│   ├── index.css               # 글로벌 스타일 & 디자인 토큰
│   │
│   ├── types/
│   │   └── index.ts            # 전체 타입 정의 (Player, Team, Match, etc.)
│   │
│   ├── data/
│   │   ├── initialData.ts      # 챔피언 130종 + 팀 10개 + 선수 100명+ 데이터
│   │   └── historyData.ts      # Worlds/MSI/LCK 역대 기록 & 명예의 전당
│   │
│   ├── store/
│   │   ├── useGameStore.ts     # Zustand 스토어 메인 (슬라이스 조합)
│   │   ├── types.ts            # 스토어 인터페이스 정의
│   │   ├── storeUtils.ts       # 유틸리티 (스케줄 생성, AI 로스터 등)
│   │   └── slices/
│   │       ├── commonSlice.ts  # 시즌 관리, 날짜, 전술, 이메일, 코칭스태프
│   │       ├── matchSlice.ts   # 매치 시뮬, 브래킷, 재정 정산
│   │       ├── financeSlice.ts # 이적, 계약, 급여, 샐러리 캡
│   │       ├── draftSlice.ts   # 밴픽 드래프트 로직
│   │       └── trainingSlice.ts# 훈련, 스탯 성장, 컨디션 관리
│   │
│   ├── utils/
│   │   ├── matchEngine.ts      # 매치 시뮬레이션 엔진 (1300줄+)
│   │   ├── draft.ts            # AI 밴픽 알고리즘
│   │   └── format.ts           # 통화/숫자 포맷팅 유틸
│   │
│   ├── views/
│   │   ├── Setup.tsx           # 구단 선택 화면
│   │   ├── Dashboard.tsx       # 메인 대시보드 (오피스)
│   │   ├── DraftRoom.tsx       # 밴픽 드래프트 룸
│   │   └── MatchViewer.tsx     # 실시간 경기 뷰어
│   │
│   ├── components/
│   │   ├── dashboard/          # 대시보드 탭 컴포넌트
│   │   │   ├── OfficeHomeTab.tsx    # 홈 (다음 경기, 순위, 메일)
│   │   │   ├── RosterTab.tsx        # 로스터 관리 (선수 상세/교체)
│   │   │   ├── ScheduleTab.tsx      # 일정표
│   │   │   ├── StandingsTab.tsx     # 리그 순위표
│   │   │   ├── BracketTab.tsx       # 토너먼트 대진표
│   │   │   └── ArchiveTab.tsx       # 역대 기록실
│   │   │
│   │   ├── TacticsTab.tsx      # 전술 설정 패널
│   │   ├── TrainingTab.tsx     # 훈련 시스템 패널
│   │   ├── StaffTab.tsx        # 코칭스태프 관리
│   │   ├── TransferMarket.tsx  # 이적 시장
│   │   ├── LeagueTable.tsx     # 리그 테이블 위젯
│   │   ├── LastMatchReport.tsx # 최근 경기 리포트
│   │   ├── SpotlightCarousel.tsx    # 선수 스포트라이트
│   │   └── PlayerPerformancePanel.tsx # 선수 성과 분석
│   │
│   ├── components/ui/          # shadcn/ui 기본 컴포넌트
│   │   ├── badge.tsx, button.tsx, card.tsx, input.tsx
│   │   ├── progress.tsx, scroll-area.tsx, separator.tsx
│   │   ├── sheet.tsx, sidebar.tsx, skeleton.tsx
│   │   ├── tabs.tsx, tooltip.tsx
│   │   └── ... 
│   │
│   ├── hooks/
│   │   └── use-mobile.ts       # 모바일 감지 커스텀 훅
│   │
│   └── lib/
│       └── utils.ts            # cn() 유틸리티 (clsx + tailwind-merge)
│
└── lib/
    └── utils.ts                # 루트 유틸리티
```

---

## ⚙️ 게임 시스템 상세

### 선수 능력치 시스템

각 선수는 **7개 핵심 능력치** (1~99)를 가지며, 이 수치가 경기 시뮬레이션의 근간을 이룹니다:

| 능력치 | 설명 | 영향 |
|--------|------|------|
| **라인전** (lanePhase) | 1:1 라인 장악력 | 초반 솔로 킬, CS 차이 |
| **메카닉** (mechanics) | 조작 숙련도 | 아웃플레이, 스킬샷 정확도 |
| **매크로** (macro) | 전략적 판단력 | 오브젝트 컨트롤, 맵 리딩 |
| **팀파이트** (teamfight) | 집단전 기여도 | 한타 승률, 딜 효율 |
| **샷콜링** (shotcalling) | 지휘 능력 | 팀 시너지 보너스 |
| **멘탈** (mental) | 정신력 | 위기 극복, 시리즈 피로 내성 |
| **일관성** (consistency) | 안정성 | 경기별 편차 크기 (높을수록 안정) |

### 챔피언 시스템

- **130종+ 챔피언**: 각각 고유한 레인·티어·스케일링·스타일 보유
- **숙련도 레벨** (1~10): 선수별 챔피언 숙련도에 따른 보너스/패널티
  - 10 숙련: +6 보너스 / 4~6 숙련: ±0 / 미숙련: -8 패널티
- **메타 티어** (1~3): Tier 1 OP 챔피언 +3, Tier 3 니치 챔피언 -3
- **카운터 매치업**: 상성 관계에 따른 추가 보너스
- **시너지 조합**: 팀 내 챔피언 간 궁합 보너스

### 재정 모델 상세

```
📊 T1 기준 주간 재정 시뮬레이션 (예시)

[수입]
├── 승리 상금:        +20,000  (패배 시: +3,000)
├── 티켓/굿즈 매출:   +26,000  (팬 260만 × 0.01)
└── 스폰서 보너스:    +1,500~  (연승 스트릭 반영)

[지출]
├── 선수단 주간 급여:  -18,875  (총 연봉 453,000 ÷ 24)
├── 코칭스태프 급여:   -변동    (고용 시)
└── 사치세:           -해당 시  (45억 초과분 × 1.2 ÷ 24)

━━━━━━━━━━━━━━━━━━━━━━━━━
승리 시 순수익:   약 +28,625 (흑자 ✅)
패배 시 순수익:   약 -8,375  (적자 ❌)
```

### 매치 엔진 핵심 메커니즘

#### 1. 골드 리드 스케일링
```
goldLeadBonus = √(goldDiff / 300)
```
- 제곱근 스케일링으로 초반 리드의 수학적 잠금(lockout)을 방지
- 6000골드 이상 차이 시 15% 확률로 **방심(complacency) 패널티** 발동

#### 2. 시리즈 적응 시스템 (BO3/BO5)
- 패배 팀: 다음 세트에서 +3 드래프트 적응 보너스
- 5세트(Silver Scrapes): 에이스 선수의 멘탈·매크로 ×1.5배 증폭
- 정신력 85 미만 선수: 세트마다 피로도 누적

#### 3. 플레이 스타일 상호작용
- **공격적** 선수: 라인전·메카닉 +4, 매크로·멘탈 -3, 갱킹에 취약 +4
- **수비적** 선수: 매크로·멘탈 +4, 라인전·메카닉 -3, 갱킹 회피 -4
- **밸런스** 선수: 보정 없음

---

## 📱 모바일 지원

LoL Manager 2026은 **모바일 퍼스트** 접근법으로 최적화되었습니다:

- ✅ 반응형 레이아웃 (375px ~ 4K 디스플레이)
- ✅ 경기 뷰어: 킬 스코어 HUD 상단 고정 + 콘텐츠 스크롤 분리
- ✅ 드래프트 룸: 모바일 전용 탭 네비게이션
- ✅ 대시보드: 컴팩트 헤더 및 터치 최적화 시트 UI
- ✅ 차트: 모바일 뷰포트 대응 여백 최적화
- ✅ `100dvh` 기반 높이 계산으로 모바일 브라우저 호환

---

## 🤝 기여하기

기여를 환영합니다! 다음과 같은 방법으로 참여할 수 있습니다:

### 기여 방법

1. 이 저장소를 **Fork**합니다
2. 기능 브랜치를 생성합니다: `git checkout -b feature/amazing-feature`
3. 변경사항을 커밋합니다: `git commit -m 'feat: Add amazing feature'`
4. 브랜치에 푸시합니다: `git push origin feature/amazing-feature`
5. **Pull Request**를 생성합니다

### 기여 아이디어

- 🌍 **다국어 지원**: 영어/일본어 등 국제화
- 📊 **시즌 통계 대시보드**: 시즌 전체 기록 시각화
- 🎵 **사운드 효과**: 경기 중계 효과음
- 🤖 **AI 강화**: 더 정교한 상대 AI 전략
- 🎨 **테마 시스템**: 다크/라이트 모드 전환
- 💾 **세이브/로드**: localStorage 기반 게임 저장

### 커밋 컨벤션

```
feat: 새로운 기능 추가
fix: 버그 수정
docs: 문서 변경
style: 코드 스타일 변경 (포맷팅 등)
refactor: 리팩토링
perf: 성능 개선
test: 테스트 추가/수정
chore: 빌드 설정, 패키지 등 기타 변경
```

---

## 📄 라이선스

이 프로젝트는 [MIT 라이선스](LICENSE)에 따라 배포됩니다.

---

## 🙏 크레딧 & 면책 조항

- 이 프로젝트는 **팬 프로젝트**로, 상업적 목적이 아닌 학습 및 엔터테인먼트 목적으로 제작되었습니다.
- 게임 내 등장하는 선수명, 팀명, 로고 등은 각 구단 및 Riot Games의 상표이며, 본 프로젝트와의 공식적인 연관은 없습니다.
- [League of Legends](https://www.leagueoflegends.com/)는 Riot Games, Inc.의 등록 상표입니다.

---

<div align="center">

**Made with ❤️ for the LCK community**

⭐ 이 프로젝트가 마음에 드셨다면 Star를 눌러주세요!

</div>
