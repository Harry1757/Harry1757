[![Harry · Frontend Developer](assets/harry.svg)](https://harry1757.vercel.app)

<p align="center">
  <a href="https://harry1757.vercel.app"><strong>포트폴리오</strong></a>　·　<a href="https://harry1757.vercel.app/resume.pdf"><strong>이력서 PDF</strong></a>　·　<a href="mailto:hsw9724@gmail.com"><strong>메일 보내기</strong></a>
</p>

## 안녕하세요, Harry입니다.

**6년 차 프론트엔드 개발자**입니다. React와 TypeScript로 편집기를 만들고, 아이폰과 LG TV에 음악 앱을 출시했습니다.

편집기를 만들면서 **실행 취소** 버튼 하나에 꽤 오래 매달렸습니다.

> 사진을 바꿨다가 실행 취소를 누르면, 원래 사진만 돌아오면 될까요?

<img width="100%" src="assets/undo.svg" alt="편집 예시. 원래 풍경을 다른 사진으로 교체한 뒤 실행을 취소하면 처음 사진과 자르기 영역이 함께 돌아옵니다.">

새 사진에 맞춘 자르기 설정이 남아 있으면 원래 사진의 구도가 달라집니다. 그래서 **BAROS 랜딩페이지 편집기**에서는 사진과 구도를 함께 복원합니다. 본문 제목을 되돌릴 때는 나중에 바꾼 공통 메뉴 색이 그대로 남도록 본문과 메뉴의 변경 이력을 나눴습니다.

<details>
<summary><strong>자동 저장 중 응답이 끊기면 어떻게 할까요?</strong></summary>

서버에는 이미 저장됐을 수도 있고, 그사이 동료가 같은 문서를 고쳤을 수도 있습니다. 그래서 서버의 문서를 다시 읽어 방금 보낸 내용과 비교합니다.

- **내용이 같으면** 응답을 기다리는 동안 생긴 최신 편집본을 이어서 저장합니다.
- **내용과 문서 버전이 모두 다르면** 자동 저장을 멈추고, 아직 보내지 못한 편집본은 메모리에 남깁니다.

동료가 수정한 문서를 자동 저장이 덮어쓰지 않는지 테스트했습니다.

[편집기 설계와 검증 과정](https://harry1757.vercel.app/#career-company-0)

</details>

## 직접 만든 도구와 앱

동료의 코드 리뷰를 기다리다 메신저를 만들었고, 매달 생활비를 엑셀에 옮겨 적다 가계부를 만들었습니다.

**건물을 누르면 프로젝트 설명으로 이동합니다.**

<p align="center"><a href="#-agent-messenger"><img src="assets/house-messenger.svg" width="16%" alt="Agent Messenger"></a><a href="#-final-review"><img src="assets/house-review.svg" width="16%" alt="Final Review"></a><a href="#-우리-가계부"><img src="assets/house-ledger.svg" width="16%" alt="우리 가계부"></a><a href="#-뭐해먹지-뚝딱"><img src="assets/house-rice.svg" width="16%" alt="뭐해먹지? 뚝딱!"></a><a href="#-agenttown"><img src="assets/house-town.svg" width="16%" alt="AgentTown"></a><a href="#-windowshade"><img src="assets/house-shade.svg" width="16%" alt="WindowShade"></a></p>

### <img align="middle" width="28" height="28" src="assets/messenger.svg" alt=""> Agent Messenger

**동료가 리뷰하기 전에 어디까지 확인할 수 있을까?**

동료에게 코드 리뷰를 요청하고 한두 시간을 기다릴 때가 있었습니다. 지금은 동료의 에이전트에 먼저 물어봅니다. 공유를 허용한 폴더에서는 아직 저장소에 올리지 않은 코드도 확인할 수 있습니다.

팀에서 써 보니 **AI의 첫 답변은 보통 5분 안에** 왔습니다. 답변을 바탕으로 쟁점을 미리 추리고 최종 검토와 승인은 팀원이 맡습니다.

에이전트가 답변을 쓰는 도중 동료가 공유를 취소하면 어떻게 될까요? 게시 직전에 권한을 다시 확인해 해당 답변이 대화에 올라가지 않도록 했습니다.

<code>TypeScript</code> <code>Node.js</code> <code>Electron</code>

[GitHub](https://github.com/Harry1757/agent-messenger-public) · [포트폴리오](https://harry1757.vercel.app/#personal-project-0)

<details>
<summary>팀 대화 화면과 예시 답변 보기</summary>

![팀 대화 화면과 예시 답변](https://raw.githubusercontent.com/Harry1757/agent-messenger-public/main/docs/images/overview.jpg)

</details>

### <img align="middle" width="28" height="28" src="assets/review.svg" alt=""> Final Review

**같은 화면을 몇 번이나 다시 고쳐야 할까?**

검수를 다시 맡길 때마다 다른 지적이 나와 같은 화면을 여러 번 고쳤습니다. 그래서 이전 결과와 대조해 새 문제만 모으고, 고쳤던 문제가 돌아오면 이전 기록에 연결하는 Codex·Claude Code 플러그인을 만들었습니다.

예를 들어 입력칸 간격을 넓히면 작은 화면에서 제출 버튼이 밀려날 수 있습니다. **같은 화면 크기에서 수정 전후를 비교**하고, 고른 항목만 고친 뒤 주요 동작을 다시 테스트합니다.

<code>JavaScript</code> <code>Playwright</code> <code>axe-core</code>

[GitHub](https://github.com/Harry1757/final-review) · [검수 시연](https://harry1757.vercel.app/#final-review-demo) · [포트폴리오](https://harry1757.vercel.app/#personal-project-5)

<details>
<summary>견본 사이트의 수정 전후 리포트 보기</summary>

![견본 사이트의 수정 전후 리포트](https://raw.githubusercontent.com/Harry1757/final-review/main/docs/images/report-preview.png)

</details>

### <img align="middle" width="28" height="28" src="assets/ledger.svg" alt=""> 우리 가계부

**두 사람이 동시에 정산을 마치면 기록도 두 건이 될까?**

매달 엑셀에 옮겨 적던 생활비를 결제할 때 기록하려고 만들었습니다. 아이폰 단축어로 결제 알림을 받고, 개인 지출은 각자 관리하면서 함께 쓴 돈만 정산합니다.

두 사람이 동시에 완료를 눌러도 **정산 기록이 한 건만 남는지** 로컬 서버에서 테스트했습니다. 확인 중에 거래가 바뀌면 정산을 멈추고 새 금액을 보여 줍니다. 아이폰에서는 TestFlight 베타를 쓰고, 웹에서는 예시 거래로 체험할 수 있습니다.

<code>SwiftUI</code> <code>React</code> <code>Python</code> <code>Firestore</code>

[GitHub](https://github.com/Harry1757/our-ledger-public) · [웹 체험](https://our-ledger-web.vercel.app/) · [포트폴리오](https://harry1757.vercel.app/#personal-project-4)

<details>
<summary>예시 거래를 사용한 PC 가계부 화면 보기</summary>

![예시 거래를 사용한 PC 가계부 화면](https://raw.githubusercontent.com/Harry1757/our-ledger-public/main/docs/images/desktop-ledger.png)

</details>

### <img align="middle" width="28" height="28" src="assets/rice.svg" alt=""> 뭐해먹지? 뚝딱!

**냉장고 사진을 보냈더니 AI가 반찬통까지 재료로 골랐습니다.**

음식과 식재료만 추리도록 요청 문구를 다듬고, 재료별 인식 신뢰도를 세 가지 색으로 표시했습니다. 사용자가 재료를 고치면 그 목록에 맞춰 남은 반찬까지 활용할 수 있는 요리를 추천합니다. iOS 앱과 서버를 직접 개발해 App Store에 출시했습니다.

<code>SwiftUI</code> <code>Next.js</code> <code>Gemini API</code>

[App Store](https://apps.apple.com/app/id6769651796) · [포트폴리오](https://harry1757.vercel.app/#personal-project-3)

### <img align="middle" width="28" height="28" src="assets/town.svg" alt=""> AgentTown

**작업 중인 AI와 내 답변을 기다리는 AI를 어떻게 구분할까?**

여러 코딩 작업을 도트 마을의 캐릭터로 표현했습니다. Codex가 질문을 남긴 뒤 다른 도구를 실행해도 제가 답할 때까지 **내 응답 필요** 표시가 남습니다. 캐릭터끼리 대결하는 중에도 질문이 오면 전투를 멈추고 작업 알림을 먼저 보여 줍니다.

<code>Python</code> <code>Electron</code> <code>Canvas 2D</code>

[GitHub](https://github.com/Harry1757/agenttown) · [데모 실행법](https://github.com/Harry1757/agenttown#로그인-없이-데모-시작) · [포트폴리오](https://harry1757.vercel.app/#personal-project-1)

<details>
<summary>데모 마을과 작업 목록 보기</summary>

![데모 마을과 작업 목록](https://raw.githubusercontent.com/Harry1757/agenttown/main/docs/images/town.png)

</details>

### <img align="middle" width="28" height="28" src="assets/shade.svg" alt=""> WindowShade

**뒤에 있던 사람이 잠깐 고개를 돌려도 화면이 바로 드러나지 않게 했습니다.**

Mac에서 창의 일부를 가리면 창을 옮기거나 크기를 바꿔도 가리개가 따라갑니다. 카메라로 얼굴 방향과 거리를 추정하는 기능은 실험 단계입니다. 자동 가림을 해제하기 전에 기다릴 시간을 정할 수 있고, 직접 가린 영역은 그대로 유지됩니다.

<code>Swift</code> <code>AppKit</code> <code>Vision</code>

[GitHub](https://github.com/Harry1757/windowshade) · [Mac 앱](https://github.com/Harry1757/windowshade/releases/latest) · [포트폴리오](https://harry1757.vercel.app/#personal-project-2)

## 회사에서 풀었던 문제

### 바로인터랙티브 · BAROS
`2026.08 ~ 현재` · 프론트엔드 전담

광고 담당자가 문구를 바꾸려면 서비스 코드를 열어야 했습니다. 편집기 기획에 참여하고 프론트엔드를 맡았습니다. **개발을 시작한 지 3개월 만에** 담당자들이 직접 블록을 조합해 랜딩페이지를 발행했습니다. 블록 24종과 템플릿을 만들고 공통 UI 패키지를 3개 앱에 적용했습니다.

- **드래그할 때마다 문서를 갱신해야 할까?**<br>
  움직이는 동안에는 미리보기만 바꾸고 마우스를 놓을 때 문서에 반영했습니다. 같은 포인터 이동 60회를 재생한 테스트에서 문서 갱신 함수 호출이 **116회에서 1회**로 줄었습니다.
- **새 공통 버튼도 검사 대상에 넣으려면?**<br>
  공통 버튼을 중복해서 만들거나 색상을 임의로 지정한 코드를 찾는 ESLint 규칙 7개를 만들었습니다. 패키지의 타입 선언을 읽어 새 컴포넌트도 자동으로 검사합니다.

[공통 컴포넌트 검사 방식](https://harry1757.vercel.app/#design-lint)

### Clesson · 음악과 리워드
`2022.05 ~ 2026.02` · 웹 지갑 · iOS · LG TV

Tracks의 iOS와 LG TV 앱을 설계부터 출시까지 맡았습니다. **LG TV에서는 음악을 재생하지 않을 때만 상단 메뉴에 갈 수 없는 문제**가 있었습니다. 리모컨 방향키로 메뉴에 가려면 미니 플레이어를 거쳐야 하는데, 재생 중인 곡이 없으면 플레이어도 사라졌습니다. 이때는 위쪽 방향키가 상단 메뉴로 바로 이어지도록 바꿨습니다.

Haio에서 사용자가 지갑으로 거래에 서명해도 토큰이 바로 발행되지는 않았습니다. 거래 번호로 발행 여부를 다시 조회한 뒤 구매 확정을 요청했습니다. 5분 안에 결과가 오지 않으면 수량 예약만 취소하도록 요청했습니다.

<details>
<summary><strong>Haio, Tracks 등 5개 서비스에서 맡은 일</strong></summary>

- **Haio** · [서비스 소개](https://medium.com/haio-music/introducing-channel-creation-playlist-curation-on-haio-4487c09c9546)<br>
  Solana·EVM 지갑 연결 · 체인별 입출금·LI.FI 브리지 · 에어드랍 시즌 1·2·토큰 프리세일

- **Tracks** · [iOS 소개](https://m.blog.naver.com/PostView.naver?blogId=labelfoundation&logNo=223148538280) · [webOS 소개](https://m.blog.naver.com/PostView.naver?blogId=labelfoundation&logNo=223333614038)<br>
  웹 지갑 공동 개발 · iOS·LG TV 앱 단독 개발·출시 · 청취·광고 보상

- **Lumu · 운영 도구**<br>
  럭키 드로우 관리 · 포인트 기프트숍·쿠폰함·행운 복권

- **Sonic AI** · [공식 소개](https://m.blog.naver.com/PostView.naver?blogId=labelfoundation&logNo=223656038975)<br>
  웹 공동 개발 · 음악 생성 요청·오디오 조작·발행 UI

- **SignAil** · [iOS 소개](https://m.blog.naver.com/PostView.naver?blogId=labelfoundation&logNo=223502561485)<br>
  iOS 단독 개발 · 음성 녹음·전송·번역 메시지·대화 이력 병합

</details>

### 테스트웍스 · Aiworks
`2021.03 ~ 2022.05`

AI 학습 데이터 플랫폼의 기존 PHP 홈페이지를 유지보수하면서 디자이너와 개편을 진행했습니다. Next.js로 옮길 때는 **얼마나 자주 바뀌는지, 누가 보는지**를 기준으로 화면을 나눴습니다. 최신 정보가 필요한 페이지는 요청마다 서버에서 만들고, 모든 방문자에게 같은 내용을 보여 주면서 변경이 드문 공개 페이지는 미리 만들었습니다.

## 주로 쓰는 기술

<p><img height="16" alt="React" src="https://img.shields.io/badge/React-61DAFB?style=flat-square&logo=react&logoColor=black"> <img height="16" alt="TypeScript" src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white"> <img height="16" alt="Next.js" src="https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white"> <img height="16" alt="SwiftUI" src="https://img.shields.io/badge/SwiftUI-0D84F3?style=flat-square&logo=swift&logoColor=white"></p>

<details>
<summary>개발 도구와 테스트 환경</summary>

- **웹** · React, Next.js(Pages Router · SSR/SSG), TypeScript, JavaScript
- **공통 UI** · Tailwind CSS, Radix UI
- **상태 관리** · TanStack Query, Zustand, Recoil, Redux-Saga
- **테스트와 개발 환경** · Vitest, Playwright, Jest, ESLint, Vite, pnpm workspace
- **앱** · Swift, SwiftUI, AVFoundation, Combine, webOS/Enact

BAROS에서는 Vitest 테스트 29개를 지속적 통합(CI) 환경에서 실행하고 Playwright 검증 스크립트 70여 개로 로컬에서 조작과 복구 흐름을 확인합니다.

Codex와 Claude Code를 쓸 때는 요구사항과 완료 기준을 먼저 정합니다. 반복 구현을 맡긴 뒤 직접 코드를 검토하고 자동화 테스트와 실제 사용으로 결과를 확인합니다.

</details>
