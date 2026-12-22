[![Harry · Frontend Developer](assets/harry.svg)](https://harry1757.vercel.app)

### 6년 차 프론트엔드 개발자 · Harry

# 반복되는 불편을<br>그냥 지나치지 않습니다.

### 직접 만들고, 써 보고, 개선합니다.

### React　·　Next.js　·　TypeScript

### [포트폴리오](https://harry1757.vercel.app)　[이력서 PDF](https://harry1757.vercel.app/resume.pdf)　[이메일](mailto:hsw9724@gmail.com)

# 경력 요약

### [바로인터랙티브](https://harry1757.vercel.app/#career-company-0)　2026.08 ~ 현재

### BAROS 편집기 프론트엔드 전담

**개발 3개월 만에** 광고 담당자가 코드 수정 없이 랜딩페이지를 직접 만들고 발행할 수 있게 했습니다.

<details>
<summary><strong>AI 초안 생성과 디자인 시스템</strong></summary>

광고 담당자가 문구를 바꾸려고 서비스 코드까지 수정하면서 오류가 반복됐습니다. 편집기 기획에 참여하고, 블록 24종과 템플릿을 조합해 페이지를 만드는 화면을 개발했습니다.

#### 참고 페이지를 편집 가능한 초안으로

참고 페이지 주소를 입력하면 화면을 구간별로 나누고, 각 구간에 맞는 블록을 찾습니다. AI가 편집기 규칙에 맞춰 초안을 만들 수 있도록 검색 증강 생성(RAG)을 도입했습니다. 찾은 블록의 설정 항목과 허용값을 AI에 전달합니다. 초안이 나오면 담당자가 문구와 이미지, 배치를 각각 바꿀 수 있습니다.

상품 탭을 눌렀는데 색상만 바뀌고 상품이 그대로인 경우도 있었습니다. 탭마다 상품 목록을 원본과 비교하고 검색어와 필터를 바꾸면 결과도 바뀌는지 검사했습니다.

#### 세 앱이 함께 쓰는 디자인 시스템

공통 UI 패키지를 3개 앱에 적용했습니다. 이미 있는 버튼을 다시 만들거나 색상을 임의로 지정한 코드를 찾는 ESLint 규칙 7개를 만들었습니다. 패키지의 타입 선언에서 컴포넌트 이름을 읽어 새로 추가한 항목도 검사합니다.

[AI 초안 생성 과정](https://harry1757.vercel.app/#baros-rag) · [공통 컴포넌트 검사 방식](https://harry1757.vercel.app/#design-lint)

</details>

<details>
<summary><strong>편집 문서 갱신을 116회에서 1회로 줄인 방법</strong></summary>

드래그 중에는 미리보기만 바꾸고 마우스를 놓을 때 편집 문서에 반영했습니다. 같은 포인터 이동 60회를 변경 전후 코드에 재생하자 문서 갱신 함수 호출이 116회에서 1회로 줄었습니다.

자동 저장 중 응답이 끊기면 서버 문서와 보낸 내용을 대조합니다. 동료가 먼저 문서를 고쳤다면 자동 저장을 멈추고 아직 보내지 못한 편집본은 메모리에 남깁니다. 이 과정에서 동료의 변경을 덮어쓰지 않는지 테스트했습니다.

</details>

---

### [Clesson](https://harry1757.vercel.app/#career-company-1)　2022.05 ~ 2026.02

### Haio·Tracks 웹 지갑 개발

웹 지갑 프론트엔드를 전담해 입출금과 토큰 결제를 구현했습니다. 음악 서비스 Tracks의 **iOS와 LG TV 앱**은 설계부터 출시까지 맡았습니다.

<details>
<summary><strong>모바일 지갑과 LG TV에서 해결한 문제</strong></summary>

#### Haio · 지갑 서명부터 발행 확인까지

사용자가 지갑에서 거래에 서명해도 토큰 발행이 늦어질 수 있습니다. 거래 번호로 발행 여부를 다시 조회하고, 발행이 확인된 뒤에만 구매 확정을 요청했습니다. 5분 안에 결과를 알 수 없으면 수량 예약만 취소하도록 요청했습니다.

#### Tracks · 리모컨으로 갈 수 없던 메뉴

재생 중인 곡이 없으면 미니 플레이어도 사라집니다. 상단 메뉴로 가는 길이 미니 플레이어를 거치도록 되어 있어, 음악을 듣지 않을 때만 리모컨으로 메뉴에 갈 수 없었습니다. 플레이어가 없을 때는 위쪽 방향키로 바로 상단 메뉴에 가도록 바꿨습니다.

</details>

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

---

### [테스트웍스](https://harry1757.vercel.app/#career-company-2)　2021.03 ~ 2022.05

### Aiworks 홈페이지 개발 전담

운영 중인 PHP 홈페이지를 **Next.js로 개편**하고 관리자 화면 개발에 참여했습니다.

<details>
<summary><strong>페이지별로 렌더링 방식을 나눈 기준</strong></summary>

최신 정보가 필요한 페이지는 요청이 올 때마다 서버에서 만들었습니다. 방문자가 달라도 같은 내용을 보여 주고 변경이 드문 공개 페이지는 미리 만들어 제공했습니다. 여러 요청의 순서와 실패 처리는 Redux-Saga에 모았습니다.

</details>

# 개인 프로젝트

코드 리뷰를 기다리거나 같은 화면을 다시 검수할 때마다 제가 쓰고 싶었던 도구를 만들었습니다.

### [내가 만든 앱으로 보낸 하루 →](https://harry1757.vercel.app/day)

건물을 누르면 해당 프로젝트로 이동합니다.

<p align="center"><a href="#-agent-messenger"><img src="assets/house-messenger.svg" width="16%" alt="Agent Messenger"></a><a href="#-final-review"><img src="assets/house-review.svg" width="16%" alt="Final Review"></a><a href="#-우리-가계부"><img src="assets/house-ledger.svg" width="16%" alt="우리 가계부"></a><a href="#-뭐해먹지-뚝딱"><img src="assets/house-rice.svg" width="16%" alt="뭐해먹지? 뚝딱!"></a><a href="#-agenttown"><img src="assets/house-town.svg" width="16%" alt="AgentTown"></a><a href="#-windowshade"><img src="assets/house-shade.svg" width="16%" alt="WindowShade"></a></p>

## <img align="middle" width="32" height="32" src="assets/messenger.svg" alt=""> Agent Messenger

### 코드 리뷰 전에 쟁점을 정리합니다

동료가 공유한 폴더에서 아직 저장소에 올리지 않은 코드까지 에이전트가 확인합니다. 팀에서 써 보니 **AI의 첫 답변은 보통 5분 안에** 왔습니다. 최종 검토와 승인은 팀원이 맡습니다.

**[GitHub](https://github.com/Harry1757/agent-messenger-public) · [포트폴리오](https://harry1757.vercel.app/#personal-project-0)**

<details>
<summary>공유 권한과 팀 대화 예시</summary>

동료가 답변 작성 도중 공유를 취소할 수도 있습니다. 게시 직전에 권한을 다시 확인하고, 공유가 취소된 자료를 담은 답변이 올라가지 않는지 테스트했습니다.

**TypeScript · Node.js · Electron**

![팀 대화 화면과 예시 답변](https://raw.githubusercontent.com/Harry1757/agent-messenger-public/main/docs/images/overview.jpg)

</details>

## <img align="middle" width="32" height="32" src="assets/review.svg" alt=""> Final Review

### 검수는 여러 번, 수정은 한 번에

이전 검수 기록과 대조해 새 문제만 모읍니다. PC와 모바일 화면에서 **수정 전후를 비교**하고, 고른 항목만 고친 뒤 주요 동작을 다시 확인합니다.

**[GitHub](https://github.com/Harry1757/final-review) · [검수 시연](https://harry1757.vercel.app/#final-review-demo) · [포트폴리오](https://harry1757.vercel.app/#personal-project-5)**

<details>
<summary>검수 방식과 리포트 예시</summary>

Codex와 Claude Code에서 쓸 수 있는 플러그인입니다. 검수 기준과 페이지 경로, 화면 크기, 대상 요소가 같으면 같은 문제로 묶습니다. 고쳤던 문제가 다시 나타나면 기존 기록과 연결합니다.

**JavaScript · Playwright · axe-core**

![견본 사이트의 수정 전후 리포트](https://raw.githubusercontent.com/Harry1757/final-review/main/docs/images/report-preview.png)

</details>

## <img align="middle" width="32" height="32" src="assets/ledger.svg" alt=""> 우리 가계부

### 함께 쓴 생활비만 정산합니다

매달 엑셀에 옮겨 적던 생활비를 아이폰 결제 알림으로 기록합니다. 개인 지출은 각자 관리하고 생활비만 나눕니다. **로그인 없이 웹에서 체험**할 수 있습니다.

**[GitHub](https://github.com/Harry1757/our-ledger-public) · [웹 체험](https://our-ledger-web.vercel.app/) · [포트폴리오](https://harry1757.vercel.app/#personal-project-4)**

<details>
<summary>정산 검증과 PC 화면</summary>

아이폰에서는 TestFlight 베타를 사용합니다. 두 사람이 동시에 정산을 완료해도 기록이 한 건만 남는지 로컬 서버에서 테스트했습니다. 확인 중 거래가 바뀌면 정산을 멈추고 새 금액을 보여 줍니다.

**SwiftUI · React · Python · Firestore**

![예시 거래를 사용한 PC 가계부 화면](https://raw.githubusercontent.com/Harry1757/our-ledger-public/main/docs/images/desktop-ledger.png)

</details>

## <img align="middle" width="32" height="32" src="assets/rice.svg" alt=""> 뭐해먹지? 뚝딱!

### 냉장고에 있는 재료부터 씁니다

냉장고 사진에서 재료를 찾아 남은 반찬까지 활용할 수 있는 요리를 추천합니다. iOS 앱과 서버를 직접 개발해 **App Store에 출시**했습니다.

**[App Store](https://apps.apple.com/app/id6769651796) · [포트폴리오](https://harry1757.vercel.app/#personal-project-3)**

<details>
<summary>식재료 인식 방식</summary>

AI가 반찬통까지 재료로 인식해 음식과 식재료만 추리도록 요청 문구를 다듬었습니다. 인식 신뢰도를 세 가지 색으로 구분해 사용자가 수정할 재료를 쉽게 찾을 수 있도록 했습니다.

**SwiftUI · Next.js · Gemini API**

</details>

## <img align="middle" width="32" height="32" src="assets/town.svg" alt=""> AgentTown

### 답변을 기다리는 AI를 한눈에

여러 AI 코딩 작업을 도트 캐릭터로 보여 줍니다. 에이전트가 질문을 남기면 캐릭터가 라운지에 모이고, 제가 답할 때까지 **내 응답 필요** 표시가 남습니다.

**[GitHub](https://github.com/Harry1757/agenttown) · [데모 실행법](https://github.com/Harry1757/agenttown#로그인-없이-데모-시작) · [포트폴리오](https://harry1757.vercel.app/#personal-project-1)**

<details>
<summary>알림 처리와 데모 화면</summary>

Codex가 질문을 남긴 뒤 다른 도구를 실행해도 대기 표시를 유지합니다. 캐릭터끼리 대결하다가도 제 답변이 필요하면 대결을 멈추고 작업 알림을 먼저 보여 줍니다.

**Python · Electron · Canvas 2D**

![데모 마을과 작업 목록](https://raw.githubusercontent.com/Harry1757/agenttown/main/docs/images/town.png)

</details>

## <img align="middle" width="32" height="32" src="assets/shade.svg" alt=""> WindowShade

### Mac에서 원하는 부분만 가립니다

창을 옮기거나 크기를 바꿔도 가리개가 따라갑니다. 다른 창과 겹치면 **화면에 보이는 부분만** 가립니다. 얼굴 방향과 거리를 추정하는 카메라 기능은 실험 단계입니다.

**[GitHub](https://github.com/Harry1757/windowshade) · [Mac 앱](https://github.com/Harry1757/windowshade/releases/latest) · [포트폴리오](https://harry1757.vercel.app/#personal-project-2)**

<details>
<summary>자동 가림 설정</summary>

다른 사람이 잠깐 고개를 돌려도 가린 부분이 바로 드러나지 않게 대기 시간을 설정할 수 있습니다. 직접 가린 영역은 자동 감지가 끝나도 그대로 유지합니다.

**Swift · AppKit · Vision**

</details>

# 웹사이트 제작 예시

- [**FOLD**](https://web-sample-gallery.vercel.app/foldwear/)　의류 편집숍
- [**사이 전시실**](https://web-sample-gallery.vercel.app/subtitle/)　독립 전시 공간
- [**빈칸**](https://web-sample-gallery.vercel.app/staylog/)　공간 대여 서비스

### [제작 예시 전체 보기 →](https://web-sample-gallery.vercel.app)

# 기술과 도구

### 웹과 디자인 시스템

React · TypeScript · Next.js · Zustand · TanStack Query<br>
Radix UI · Tailwind CSS · ESLint

### 앱과 서버

Swift · SwiftUI · Enact · Electron<br>
Node.js · Python · SQLite · Cloud Run

### 테스트 자동화

Vitest · Playwright · Jest

<details>
<summary>테스트 환경과 AI 활용 방식</summary>

BAROS에서는 Vitest 테스트 29개를 지속적 통합(CI) 환경에서 실행하고 Playwright 검증 스크립트 70여 개로 로컬에서 조작과 복구 흐름을 확인합니다.

Codex와 Claude Code를 쓸 때는 요구사항과 완료 기준을 먼저 정합니다. 반복 구현을 맡긴 뒤 직접 코드를 검토하고 자동화 테스트와 실제 사용으로 결과를 확인합니다.

</details>
