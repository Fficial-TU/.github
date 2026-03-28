<div align="center">

<img src="https://raw.githubusercontent.com/Tarikul-Islam-Anik/Animated-Fluent-Emojis/master/Emojis/Hand%20gestures/Waving%20Hand.png" width="80" />

# Ficial

### 손으로 배우는 수화 AI 스튜디오

**실시간 손 인식 | 3D VRM 아바타 | 한국 수화 지화 학습 플랫폼**

<br/>

![React](https://img.shields.io/badge/React-61DAFB?style=for-the-badge&logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![Three.js](https://img.shields.io/badge/Three.js-000000?style=for-the-badge&logo=threedotjs&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=for-the-badge&logo=vite&logoColor=white)
![TailwindCSS](https://img.shields.io/badge/Tailwind-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)
![MediaPipe](https://img.shields.io/badge/MediaPipe-0097A7?style=for-the-badge&logo=google&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white)

</div>

<br/>

## What is Ficial?

**Ficial**은 한국공학대학교(TU Korea) 팀 프로젝트로 개발된 **한국 수화 AI 플랫폼**입니다.

카메라로 손 모양을 실시간으로 인식하고, 3D 캐릭터가 수화를 시연하며, 누구나 수화를 쉽게 배울 수 있는 통합 환경을 제공합니다.

<br/>

## Core Features

<table>
<tr>
<td width="50%">

### :raised_hand: 실시간 손 인식
MediaPipe HandLandmarker와 CNN-LSTM 딥러닝 모델을 결합하여 **16개 한국 수화 자모**를 실시간으로 인식합니다. 웹캠만 있으면 별도 장비 없이 바로 사용할 수 있습니다.

</td>
<td width="50%">

### :bust_in_silhouette: 3D VRM 아바타
Three.js 기반 3D 캐릭터가 가슴 앞에서 수화 동작을 시연합니다. VRM 포맷을 지원하여 **다양한 캐릭터**로 교체할 수 있으며, VRoid Studio 모델도 호환됩니다.

</td>
</tr>
<tr>
<td width="50%">

### :books: 수화 교육 센터
커리큘럼 기반 단계별 학습 시스템으로, 자음/모음을 순서대로 배울 수 있습니다. 3D 아바타가 시연하고, 학습자는 카메라로 따라하며 연습합니다.

</td>
<td width="50%">

### :brain: AI 모델 학습
웹 브라우저에서 직접 학습 데이터를 수집하고 모델을 재학습할 수 있습니다. 학습 전/후 정확도를 비교하고, 검증 모드로 성능을 평가합니다.

</td>
</tr>
</table>

<br/>

## Architecture

```
                    ┌──────────────────────────────┐
                    │     Frontend (React + Vite)   │
                    │                              │
                    │  ┌────────┐   ┌───────────┐  │
                    │  │ 수화교육 │   │ 수화해석   │  │
                    │  │  센터  │   │  허브     │  │
                    │  └───┬────┘   └─────┬─────┘  │
                    │      │              │        │
                    │  ┌───┴──────────────┴────┐   │
                    │  │    VRM 3D 아바타 엔진   │   │
                    │  │  Three.js + @pixiv/vrm │   │
                    │  └───────────┬───────────┘   │
                    │              │               │
                    │  ┌───────────┴───────────┐   │
                    │  │  MediaPipe Hand Tracker │   │
                    │  └───────────┬───────────┘   │
                    └──────────────┼───────────────┘
                                   │ WebSocket
                    ┌──────────────┼───────────────┐
                    │  Python AI Server (PyTorch)   │
                    │  CNN + BiLSTM + Attention     │
                    │  16-class Jamo Classifier     │
                    └──────────────────────────────┘
```

<br/>

## Repositories

| Repository | Description | Stack |
|:-----------|:------------|:------|
| [**Ficial**](https://github.com/Fficial-TU/Ficial) | 메인 앱 - 수화 인식 + 3D 아바타 + 교육 플랫폼 | React, Three.js, MediaPipe, PyTorch |
| [**sign-to-skeleton**](https://github.com/Fficial-TU/sign-to-skeleton) | 수화 영상 스켈레톤 데이터 전처리 | Python, OpenCV |
| [**presentation**](https://github.com/Fficial-TU/presentation) | 프로젝트 발표 자료 및 데모 | HTML, CSS |

<br/>

## Project Progress

```
전체 진행률  ████████████████████░░░░  15/25 완료 (60%)

완료  ■■■■■■■■■■■■■■■  15건
진행중  ■■■■■  5건
대기중  ■■■■■  5건
```

| Phase | Status | Description |
|:------|:------:|:------------|
| 핵심 인프라 | :white_check_mark: | React + Vite + CI/CD + Python AI 서버 |
| 실시간 인식 워크플로 | :white_check_mark: | MediaPipe + WebSocket + CNN-LSTM 추론 |
| 통계/검증/모델운영 | :white_check_mark: | 인식 통계, 검증 모드, 모델 관리 센터 |
| 3D VRM 아바타 시스템 | :white_check_mark: | VRM 로딩, 포즈 적용, 멀티 캐릭터 |
| VRM 본 축 안정화 | :white_check_mark: | Euler ZXY 순서, twist constraint 대응 |
| 화면 연결 및 통합 | :construction: | 번역기, 스튜디오, 아바타 생성 연결 |
| 포즈 애니메이션 | :hourglass: | 포즈 간 보간, 자연스러운 전환 |
| 메인 디자인 개선 | :hourglass: | 랜딩 페이지 리디자인 |

<br/>

## Quick Start

```bash
# Frontend
npm install && npm run dev

# AI Server (optional)
cd python_ai && pip install -r requirements.txt && python server.py

# All-in-one
npm run dev:with-ai
```

<br/>

---

<div align="center">

**한국공학대학교 (TU Korea) | 2026**

:star: 이 프로젝트가 도움이 되셨다면 Star를 눌러주세요!

</div>
