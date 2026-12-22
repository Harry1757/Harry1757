# 안녕하세요, 프론트엔드 개발자 황순환입니다 👋

**복잡한 기능을, 쉽게 쓰는 화면으로 만듭니다.**

React · Next.js · TypeScript를 중심으로 제품을 개발하는 **6년차 프론트엔드 개발자**입니다. (2021.03 첫 입사)
React 편집 도구와 공통 UI를 설계하고, Next.js(Pages Router · SSR/SSG) 웹 서비스를 개발·운영했습니다.
웹뿐 아니라 iOS·LG TV 앱을 개발하고 출시한 경험도 있습니다.

**[포트폴리오](https://harry1757.vercel.app)** · **[이력서 PDF](https://harry1757.vercel.app/resume.pdf)** · **[메일 보내기](mailto:hsw9724@gmail.com)**

## 주로 이런 일을 합니다

- **복잡한 편집 흐름 설계** — 이미지 조작, 실행 취소, 자동 저장과 충돌·실패 처리를 연결합니다.
- **공통 UI와 개발 기준 정리** — 컴포넌트·타입·스타일을 공통화하고 여러 앱에 적용합니다.
- **실제 사용 흐름 검증** — 단위 테스트, 브라우저 테스트, 팀원의 실제 제작 과정으로 결과를 확인합니다.

## 경력

| 회사 | 기간 | 주요 경험 |
| --- | --- | --- |
| **바로인터랙티브** | 2026.08–현재 | BAROS 2.0 랜딩 에디터 골격부터 개발·사내 도입 · 공통 UI 패키지 설계·3개 앱 적용 |
| **Clesson** | 2022.05–2026.02 | Web3 음악·리워드 서비스 · 지갑·입출금·토큰 결제 · Tracks iOS·webOS와 SignAil iOS 단독 개발·출시 |
| **테스트웍스** | 2021.03–2022.05 | AI 학습 데이터 플랫폼 Aiworks · PHP 화면의 Next.js 재구현·공통 모듈 개발 |

### 최근 작업: BAROS 2.0 · Landing Studio

편집기 앱을 골격부터 만들어 **3개월 만에 사내 랜딩 제작에 도입**했습니다. 랜딩 블록 24종, 업종별·팀 템플릿, 여러 페이지 사이트 발행과 상담 신청서를 구현했습니다.

- 드래그 중에는 CSS 변수와 미리보기만 갱신하고, 손을 떼면 문서에 한 번 반영합니다. 동일한 포인터 이동 60회를 전후 코드에 재생해 **편집 문서 갱신 함수 호출 116회 → 1회**를 확인했습니다.
- 서버 초안·편집 잠금·자동 저장을 연결하고, 버전(ETag) 충돌이나 저장 실패 시 편집 내용을 보존합니다.
- **Vitest 29개는 CI**, **Playwright 검증 스크립트 70여 개는 로컬**에서 실행해 조작·저장·복구 흐름을 확인합니다.

BAROS는 사내 비공개 제품으로, 화면과 소스 대신 [포트폴리오에 설계 판단과 검증 방법](https://harry1757.vercel.app/#career-company-0)을 정리했습니다.

### 함께 만든 서비스

| 서비스 | 제가 맡은 부분 | 당시 공식 자료 |
| --- | --- | --- |
| **Haio** | Solana·EVM 지갑 연결 · 체인별 입출금·LI.FI 브리지 · 에어드랍 시즌 1·2·토큰 프리세일 | [서비스 소개](https://medium.com/haio-music/introducing-channel-creation-playlist-curation-on-haio-4487c09c9546) |
| **Tracks** | 웹 지갑 공동 개발 · iOS·LG TV 앱 단독 개발·출시 · 청취·광고 보상 | [iOS 소개](https://m.blog.naver.com/PostView.naver?blogId=labelfoundation&logNo=223148538280) · [webOS 소개](https://m.blog.naver.com/PostView.naver?blogId=labelfoundation&logNo=223333614038) |
| **Lumu · 운영 도구** | 럭키 드로우 관리 · 포인트 기프트숍·쿠폰함·행운 복권 | — |
| **Sonic AI** | 웹 공동 개발 · 음악 생성 요청·오디오 조작·발행 UI | [공식 소개](https://m.blog.naver.com/PostView.naver?blogId=labelfoundation&logNo=223656038975) |
| **SignAil** | iOS 단독 개발 · 음성 녹음·전송·번역 메시지·대화 이력 병합 | [iOS 소개](https://m.blog.naver.com/PostView.naver?blogId=labelfoundation&logNo=223502561485) |

## 직접 만든 도구들

- **Agent Messenger** · [공개 소스](https://github.com/Harry1757/agent-messenger-public) · [설명](https://harry1757.vercel.app/#personal-project-0)<br>
  팀에서 코드 리뷰에 쓰는 메신저. 동료가 공유한 폴더에서 아직 저장소에 올리지 않은 코드까지 확인

- **Final Review** · [GitHub](https://github.com/Harry1757/final-review) · [설명](https://harry1757.vercel.app/#personal-project-5)<br>
  PC·모바일 화면을 검수하고 수정 전후를 비교해 고칠 항목을 고르는 Codex·Claude Code 플러그인

- **우리 가계부** · [GitHub](https://github.com/Harry1757/our-ledger-public) · [웹 체험](https://our-ledger-web.vercel.app/) · [설명](https://harry1757.vercel.app/#personal-project-4)<br>
  선택한 앱의 결제 알림을 단축어로 받아 금액·가맹점을 확인하고 기록하는 iPhone·PC 가계부. iOS TestFlight 베타

- **뭐해먹지? 뚝딱!** · [App Store](https://apps.apple.com/app/id6769651796) · [설명](https://harry1757.vercel.app/#personal-project-3)<br>
  냉장고 사진의 재료 인식 → 레시피 추천 → 장보기. iOS 앱과 API 서버를 개발해 App Store 출시

- **AgentTown** · [GitHub](https://github.com/Harry1757/agenttown) · [설명](https://harry1757.vercel.app/#personal-project-1)<br>
  AI 코딩 작업을 도트 캐릭터로 보여 주고 내 답변이 필요할 때 알려 주는 앱

- **WindowShade** · [GitHub](https://github.com/Harry1757/windowshade) · [설명](https://harry1757.vercel.app/#personal-project-2)<br>
  창을 따라 움직이는 Mac용 창 가리개. 얼굴·손동작 감지는 실험 기능

## 주력 기술

![React](https://img.shields.io/badge/React-61DAFB?style=flat-square&logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white)
![SwiftUI](https://img.shields.io/badge/SwiftUI-0D84F3?style=flat-square&logo=swift&logoColor=white)

- **웹** — React · Next.js · TypeScript · JavaScript
- **공통 UI** — Tailwind CSS · Radix UI
- **상태·데이터** — TanStack Query · Zustand · Recoil · Redux-Saga
- **테스트·개발 환경** — Vitest · Playwright · Jest · ESLint · Vite · pnpm workspace
- **앱** — Swift · SwiftUI · AVFoundation · Combine · webOS/Enact

## AI와 일하는 방식

Codex·Claude Code를 활용합니다. 작업 전에 요구사항과 완료 기준을 정리하고, 반복 구현을 맡긴 뒤 **코드 리뷰·자동화 테스트·실제 사용**으로 확인합니다.
에이전트 간 자료 조회와 질문·응답을 연결하는 실험은 Agent Messenger로 이어가고 있습니다.

더 자세한 구현 경험과 검증 근거는 [포트폴리오](https://harry1757.vercel.app)에서 확인할 수 있습니다.
