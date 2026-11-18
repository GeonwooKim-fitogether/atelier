# Session Handoff

> 매 세션 종료 전 의무 commit. 다음 세션 시작 시 의무 read. 세션 단절 영향 최소화 (decisions.md *세션 인계 의무 원칙* 정합).

---

## 2026-11-18 세션 — 새 안건 physical-ai-grant (피지컬 AI 정부과제)

이 절은 아래의 mobile-rosary 인계와 별개인 새 안건의 인계다. mobile-rosary 의 위치는 아래 절과 `idea/mobile-rosary/_meta.md` 가 그대로 정본이다.

- **현재 위치**: 01 Intake 완료, 02 Research 조사 완료. 공방장의 훑음과 판정을 기다린다.
- **다음 세션 첫 행위**: `idea/physical-ai-grant/_meta.md` 를 읽고, 공방장이 보강 조사와 03 진입 가운데 무엇을 택했는지 확인한 뒤 그대로 진행한다.
- **범위**: 05단계까지만 쓴다. 05의 결론은 "어느 과제에 어떤 주제로 지원하나"다.
- **주의 1**: 이 저장소는 공개다. 사내 자산 조사(고객 현장 수치, 계약 내용)는 저장소에 넣지 않는다. 비공개 보고 자료의 부록으로만 있다.
- **주의 2**: 조사 환경에서 웹 원문 열람이 막혀 있었다. 외부 수치를 쓰기 전에 원문을 다시 확인한다.
- **현황판**: 정본 현황판(`workflows/type1-external-service.html`)에는 이 안건이 아직 올라가 있지 않다. 현황판은 안건 하나(mobile-rosary)의 9단계 카드로 짜여 있어, 둘째 안건을 어떻게 올릴지는 공방장의 결정이 필요하다.

---

## 마지막 세션 종료 — 2026-05-31 (묶음 2 완전 마무리 + atelier 시스템 강화 + 다음 세션 묶음 3 진입 대기)

### 다음 세션 시작 자리 — 묶음 3 (해결책 찾기)

**현재 위치**: mobile-rosary 묶음 2 (외부 정보 모으고 정리) 완전 마무리. 진행 결정 받음. 다음 세션에서 묶음 3 시작.

**묶음 3 = 04단계 (아이디어 펼치기) + 05단계 (우선순위 정하기)**.

### 새 세션 첫 작업

1. 분석 파일 (`idea/mobile-rosary/03-analysis.md`) 읽고 묶음 2 결과 확인 (Hallow 완전 분해·진입 시퀀스 포함)
2. Dashboard 두 파일 읽기 (`workflows/type1-external-service.html` + `workflows/node-graph.html`) — 현재 상태 확인
3. 04단계 시작 — *어떻게 하면* 질문 (HMW) 6개에서 가능한 해결책 아이디어 모두 펼침

### 묶음 3 시작에 필요한 입력 자료

**우리 자리 가설 (한 줄)**:
> 매일 묵주기도하는 한국 가톨릭 신자 (5 segment)가 잠자기 전·대중교통에서 *손 없이·화면 없이* 5단 통합 완주할 수 있는 한국어 묵주기도 앱. WYD 2027 다국어 확장으로 글로벌 4 권역까지.

**갈 길 (해결 톤)**:
- 점진 + 영역 이식 (기존 묵주기도 흐름 유지 + 명상 앱·sleep 앱 흐름 가져옴)
- 5 segment 단계적 정합 (A·B 핵심·시니어 → C·D 라이트·가족 → E WYD 청년)
- V1 = iOS 우선 (CEO 검증 가능 + iOS 26.4 entitlement 출시) · V1.5 Android 검토

**04단계 발산할 자리 — HMW 6 질문**:
1. 어떻게 하면 *한국어 음성 가이드 톤*이 한국 신자에게 어색하지 않게? (사제 voice clone vs Naver Clova vs 성우)
2. 어떻게 하면 *5 segment 다 만족*시키되 V1은 핵심만 박을까?
3. 어떻게 하면 *다중 지향*을 단순하게 시각화할까?
4. 어떻게 하면 *잠자기 전 자동 종료*를 부드럽게 박을까?
5. 어떻게 하면 *54일 빠짐 처리*를 부드럽게 박을까?
6. 어떻게 하면 *가족 계정·자녀 모드*를 분리할까?

**05단계 수익 모델 lock-in 후보** (분석 파일에서 4 후보):
- 완전 무료 + Founding Member 평생 $9~$19 (Y1 한정)
- 평생 결제 $19~$49 + 가족 평생 $49~$89
- 본당 단체 라이선스 $199~$499/년 (B2B)
- 광고 = 금지 (CEO·시장 모두 거부)

**참조 영감**:
- Hallow CarPlay (영어권 1위 사례)
- Wrist Rosary Apple Watch (햅틱)
- Calm·Headspace (잠자기 전 모드·80px 터치·400~600ms 전환·점진 음량)
- Naver Clova / ElevenLabs (한국어 TTS)
- WYD 2027 서울 (글로벌 진입 자리)

### 시장 진입 시퀀스 4 단계 (묶음 3 우선순위 결정 시 참고)

- **1차 한국** (Y1·SOM ~50만)
- **2차 아시아** (Y2 WYD 전후·9,000만)
- **3차 스페인·포르투갈어권** (Y3+·**3억+ 가장 큰 시장 ★**)
- **4차 영어권** (Y4+·니치 진입·Hallow 회피)

→ V1·V1.5는 1·2차 정합. V2부터 3차 정합. 묶음 3 우선순위 결정 시 *1·2차 정합 기능*에 무게.

### 이번 세션 (2026-05-31) 박은 것

**기억 13개 신규** (전체 22→37개)
- 작업 룰 5개: 정정 = 패턴·근본·시스템 3단계 (correction-as-pattern) · 메모리 적용 확인 (memory-apply-check) · CEO 시점 자체 점검 (ceo-eye-self-check) · 내용 즉시·디자인만 마무리 (content-now-design-later) · CEO 단축어 5개 (ceo-shortcuts)
- 화면 시각화 룰 8개: 색은 의미만 (color-only-when-meaningful) · 항목 제목 강조 (section-header-prominence) · 진짜 시각화 (visualize-real-not-ascii) · 포지셔닝 맵 좌표 평면 (positioning-map-fm) · 시장 1위 완전 분해 (category-king-deconstruction) · 진입 시퀀스 (entry-sequence-strategy) · 전략 시각화 의무 (strategy-visualization-mandate) · 강조 = 회색 + 좌측 line (dashboard-emphasis-style) · BMC 9 블록 풀 채움 (bmc-all-blocks-filled) · L1·L2 깊이 동기 (dashboard-deep-sync) · 도구 결론 박스 (tool-conclusion-mandate)
- ⚠ 모든 atelier 공통 lock-in 2개: 대화도 평이 한국어 (agent-ceo-talk-tone) · UX = 위에서부터 (top-down-ux-mandate)

**전체 매뉴얼 (atelier-stage-framework) 강화**
- 사업 영역 보편 도구 8 → **10개** (⑨ 시장 1위 분해 ⑩ 진입 시퀀스 신규)
- 화면 시각화 통합 매뉴얼 section 신규
- 기억 사슬 재구조화 (구조·진행 / 사업 도구 / 상품 도구 / 화면 룰 / Agent 룰 / 대화·UX 공통 룰)

**Dashboard render 깊이 동기 완료**
- 03 카드 사업 영역 deep (시장 분해·경쟁사·포지셔닝 맵 FM·BMC 9 블록·수익 모델·Wedge·**Hallow 완전 분해**·**진입 시퀀스 4 단계**)
- 03 카드 상품 영역 deep (Persona 5명·세그먼트 비교·피처 매트릭스·gap·차별 가치)
- 03 카드 서비스 영역 deep (우회 4유형·솔루션 톤·전달·기술·UX 톤)
- 02 카드 Deep Research 자료 deep (Hallow 가격 segment별·지표·54일 룰·사용 맥락·TTS·iOS 26.4)
- 사이드바 Top-Down 위계 정정 (묶음 박스 분리·완료/진행/대기 시각 분리)

**분석 파일 (03-analysis.md) 깊이 동기 완료**
- 2.5 시장 1위 완전 분해 (Hallow) 신규 박음
- 5.5 시장 진입 시퀀스 전략 4 단계 신규 박음

### 다음 세션 의무 룰 (이번 세션 박은 새 룰)

- 모든 응답·자료에 평이 한국어 (작업 jargon·약어 금지)
- UX 설계 시 위에서부터 5 layer 위계 먼저 (자료 박기 전 layer 설계)
- 작업 시작 전 관련 기억 다 읽고 적용 룰 명시 후 시작
- 작업 완료 후 CEO 시점으로 다시 보고 간극 발견 시 자동 정정
- CEO 정정 받을 때 = 근본 원인 + 같은 종류 전체 점검 + 기억 박음 3단계
- 화면 강조 = 회색 단색 + 좌측 2px line만 (강한 채도 배경·shadow·glow 금지)
- 모든 시각화 도구 끝에 결론·판독 박스 의무

---

## 이전 세션 종료 — 2026-05-30 (근본 원인 분석 + 시스템 박음 + Dashboard deep 재진행)

### 현재 작업 단위
**mobile-rosary 묶음 2 완료 ✓ — Deep Research (02, 20 page) + 빵빵·풍성·깊이 (03, 25 page). Dashboard 02·03 카드 deep render 완료 (각 셀 실제 표·시각화). 진행 결정. 다음 세션 = 묶음 3 (Stage 04 발산 + 05 우선순위) 진입.**

### 이번 세션 핵심

**CEO 본질 정정 + 근본 원인 분석**:
- CEO 화남 *"이게 다야?"* + *"왜 계속 짜증나게 이럴 짓을 반복하는데"* + *"이거 근본 원인 분석해"*
- 표면 = Dashboard 03 카드가 25 page deep 자료를 bullet 5개로 요약 압축
- 깊은 = Agent가 자기 시점으로만 "완료" 판정·CEO 시점으로 다시 보는 자리 없음
- 5 표면 원인: (1) 사건만 처리 패턴 X (2) 메모리 박았다=끝 (3) 외부인 눈 부재 (4) design-polish 잘못 해석 (5) "진행" 즉시 다음

**MEMORY 5개 신규 commit (19→24 entry)**:
- `correction-as-pattern` — 정정 받을 때 근본 원인 + 같은 종류 전체 점검 + 시스템 박음 3단계 의무
- `memory-apply-check` — 작업 시작 전 관련 메모리 다 읽고 적용 룰 명시 후 시작
- `ceo-eye-self-check` — 작업 완료 후 CEO 시점 검수 + 간극 자동 정정 + 보고
- `content-now-design-later` — design-polish-at-end 정정 (디자인만 마무리·내용 즉시)
- `ceo-shortcuts` — 5 단축어 (패턴 박아·self-check·근본 박아·메모리 확인·deep 박아)

**CEO 프롬프트 가이드 박음** (CEO에게 답변):
- 5 박음 방식 (자리만 X·메모리 적용 확인·CEO 시점 self-check·정의·경계·반례·근본 원인 같이) + 만능 템플릿 + 5 단축어

**Dashboard render**:
- `type1-external-service.html` 03 카드 상품·서비스 영역 deep 표 박음 (Persona 5명 6 block·세그먼트 비교 7×5·피처 매트릭스 7×19 실제 ●○·gap·차별 가치·우회 4유형·솔루션 톤·전달·기술 iOS/Android·TTS 비교·UX 톤·Calm/Headspace·한국 가톨릭 시각)
- `type1-external-service.html` 02 카드 deep 추가 (Hallow 가격 segment별·Hallow 지표·권역별 디지털 선교·54일 빼먹음 룰·사용 맥락 3 column·한국어 TTS·사제 voice clone·iOS 26.4·한국 모바일)
- `node-graph.html` 동기 확인 — 01·02·03 col 모두 `done`·03 status "완료 ✓ · Persona 5 · 진행"·sub 노드 14개 정합

### 다음 세션 시작 입력
- **현재 위치**: 묶음 3 진입 직전 (Stage 04 발산 + 05 우선순위)
- **갈 길**: 점진 + 영역 이식 (기존 묵주기도 흐름 + 명상 앱 흐름)
- **5 segment 정합 단계적**: A·B (V1) → C·D (V1.5) → E (V2 WYD 2027 전)
- **HMW 후보 6개** (03-analysis.md `묶음 3 입력`):
  - 한국어 음성 가이드 톤 (사제 voice clone vs Naver Clova vs 성우)
  - 5 segment 다 만족시키되 V1은 핵심만
  - 다중 지향 단순 시각화
  - 잠자기 전 자동 종료 부드럽게
  - 54일 빠짐 처리 부드럽게
  - 가족 계정·자녀 모드 분리
- **수익 모델 후보** (Stage 05 lock-in): 완전 무료·Founding·평생 결제·가족 평생·본당
- **참조 영감**: Hallow CarPlay·Wrist Rosary Apple Watch·Calm·Headspace 잠자기 전 모드·Naver Clova/ElevenLabs TTS

### 새 작업 의무 룰 (이번 세션 박음)
- 모든 작업 시작 전 = `memory-apply-check` 발동 (관련 메모리 적용 룰 명시)
- 모든 작업 완료 후 = `ceo-eye-self-check` 발동 (CEO 시점 검수 + 보고)
- CEO 정정 받음 = `correction-as-pattern` 3단계 (근본 + 전체 점검 + 메모리 박음)
- Dashboard render = `content-now-design-later` (내용 즉시·디자인만 마무리)

---

## 이전 세션 종료 — 2026-05-27 (2nd session)

### 현재 작업 단위
**mobile-rosary Stage 03 Analysis 완료 ✓ — 8 sub-step 모두 박음. 판정: 진행 (Pass). 다음 세션 Stage 04 Ideation 진입.**

### 진행 중 / 완료 / 대기

**완료 (이번 세션)**:
- **책 frame 위치 확인** — 책 3장(Persona·어피니티만) 외에 1·2·4·5장 TOC 훑음. *포지셔닝·경쟁분석 form 위치 = 책 2장 p56~58* 발견:
  - p56 *시장의 성장 방향성을 보는 포지셔닝 맵* (2축×4사분면, 의류시장 예시)
  - p57 *경쟁 분석(competitive analysis)* (3~5 경쟁자 × 피처 ●○ 매트릭스, Uber·Lyft·Taxi 예시)
  - p58 *Mission* (분석할 경쟁사·피처 박는 표)
- **새 원칙** — 책 frame 장(chapter) 위치와 atelier stage 위치 다를 수 있음. form만 책 정합. (책 2장 form → atelier Stage 03 자리.) → MEMORY `book-frame-stage-mapping` commit.
- L2 [03-analysis.md](idea/mobile-rosary/03-analysis.md) 3.3 책 form 정합 정정 — 책 frame 정합 line 박음 + ② 피처 매트릭스 (5 경쟁자 × 11 피처) 신규 박음 + 기존 풍경 표는 *③ atelier 보완* 위치로 + 우회 4유형 *⑤ atelier 자체 frame* 표시.
- L1 Dashboard Project 03 card 3.3 render — form-block 통째 박음 (① positioning-plot · ② feature-matrix table · ③ 우회 4유형 bullet). 기존 3.3~3.5 예고 → Output 트리 + 3.4~3.5 예고 분리.
- Process & Policy 3.3 panel 정정 — Input·행위·Output·출처(『프로덕트 기획』 2장 p56~58)·자체 frame 5 info-line 박음 + 피처 매트릭스 sample form-block 신규 + Competitor Landscape table은 ③ 보완 위치 명시 + ④ 우회 4유형 form-block 추가.
- _meta.md status·history 갱신 (3.3 ✓ 박음)
- idea-funnel.md 2026-05-27 3.3 entry 박음 + 3.2 재정정 line 추가
- MEMORY index 갱신 (11 → 12 memory: `book-frame-stage-mapping` 박음)
- poppler PDF 추출 — PATH 새 세션 미적용 → 직접 bin path 호출 + pdftoppm으로 chapter PNG 10p × 4 chapter 추출 + Read 도구로 image 읽음. *Reference/_pages/, ch1-toc-01.png 등 작업 잔여 파일 남아있음 (cleanup pending)*.

**완료 (재정정 cycle — CEO 본질 정정 4회)**:
- (1) 헤더 통일성 — 3.1 `tree-h1` form으로 3.2·3.3 통일. form-title 헤더 제거.
- (2) X축 선정 로직 정정 — *가벼움/무거움(제품 속성)* → *단편 세션 ↔ 통합 세션 (사용자 의사결정)*. (Y축 무료/유료는 제품 속성 결함 남음, CEO 박음 받음 대기.)
- (3) 비교 기준 통제 — 디지털 앱 8 + 하이브리드 1만 (물리·우회 매트릭스 외, CEO 정합 인정).
- (4) 시각 분류 5 layer — 색 카테고리(청=앱·주=하이브리드) + 크기 시장강도 + 지역 suffix([KR/EN/MULTI]) + 후보 영역 음영(★ 제거 강조 절제) + 범례.
- 용어 정정 — *"짬시간"* → *"단편 세션"* (6 파일 전 시스템).
- MEMORY `positioning-matrix-principles` 신규 commit (13 memory).

**완료 (9차 cycle — Dashboard 이중 파일 동기)**:
- CEO 정정 *"workflow는 왜 아직 그대로 있어 동그라미가? Node Graph도 같이 항상 같이 업데이트"*
- `type1-external-service.html` 정정:
  - Sidebar Workflow Map dot — Stage 02 done · Stage 03 done + active · Stage 04 in-progress
  - Work Status panel 진행 line 정정 (Stage 03 ✓·Stage 04 진입 대기)
  - Session Handoff panel 대기 큐 line 정정
- `node-graph.html` 정정:
  - CSS `.col.done` 신규 (모든 node-dot 청록 · card border 청록 · title 청록)
  - CSS `.stage-status.done` badge 신규
  - Stage 01·02·03 col에 `done` 클래스 박음
  - Stage 03 sub-step 재편 (3.1~3.8 8개 카드) — Empathy Map 제거 · 책 6 block 정합 · CEO 톤 헤더
  - 노드 ID 변경 + connection JS 정정 (n-03-pos-axes·n-03-comp-pick·n-03-feat·n-03-tone·n-03-check 등 신규)
- MEMORY `dashboard-dual-file-sync` 신규 commit (15 memory) — 두 파일 동시 동기 의무·점검 체크리스트.

**완료 (8차 cycle — Stage 03 완료 · 판정: 진행)**:
- sub-step 간 시각 공간 박음 (CSS `.output-card.stage-card > .o-tree:not(:first-of-type) { margin-top: 32px; }`)
- 3.8 마지막 점검 박음 (CEO 톤) — L2 + L1 Dashboard
- 반증·약점 점검 5건 모두 답변
- 진행 여부 6 기준 모두 충족
- **결론: 진행 ✓** → Stage 04 Ideation 진입 대기
- `_meta.judgments.analysis = Pass` lock-in
- Dashboard status `03 완료 · 판정: 진행 ✓`

**완료 (7차 cycle — 3.1~3.7 전체 CEO 톤 lock-in)**:
- CEO 박음: *"3.6 아주 맘에 들어 나머지 3.1~모두 이렇게 수정해주고 앞으로도 이렇게 작성해줘"*
- MEMORY `dashboard-ceo-tone` 강화 — DEFAULT 톤 명시 (frontmatter + 본문 ⚠ DEFAULT 헤더)
- L1 Dashboard 03 card 모든 sub-step 헤더 *질문 형태 평이 한국어*로 통일 (3.1 진짜 있는가 / 3.2 누가 강한가 / 3.3 어디에 자리잡나 / 3.4 경쟁자 모습 / 3.5 우리만 다른 기능 / 3.6 사람들 시도 방식 / 3.7 사업화 가능한가 / 3.8 진행 여부 결정)
- 각 sub-step에 *왜 필요한가·표 읽는 법·결론 박스* 평이 한국어로 박음 + atelier jargon 제거
- L2 03-analysis.md 8개 sub-step 헤더 정정 + 머리글 정정
- **앞으로 작업 default 박힘** — 모든 신규 Dashboard·CEO 자료 평이 한국어

**완료 (6차 cycle — 3.6 CEO 톤 재정정 + 3.7 BMC 박음)**:
- CEO 정정 — *"여전히 너의 톤으로 글을 쓰고 있는데 전혀 이해가 안돼.... 데시보드는 나가 보고 이해를 해야하는 영역"*
- 원인: atelier jargon (Pain·우회·솔루션 톤·frame 정합) + 별표 `*...*` 렌더 깨짐 + 한 문장 다개념 압축 + 메타 정보 본문 박음
- 정정: 평이한 자연 한국어로 3.6 전면 재작성 (① 기존 방식 그대로 / ② 다른 분야에서 빌려옴 / ③ 자기만의 방식 발명 / ④ 시도조차 안 함). HTML em·strong 박음.
- MEMORY 신규 `dashboard-ceo-tone` commit (14 memory) — Dashboard·CEO 청중 자료는 평이한 자연 한국어. atelier jargon 대체 사전.
- 3.7 BMC 1차 박음 — Value Propositions·Customer Segments·Channels·Revenue Streams 4 블록 (Stage 05 5 블록 pending). Dashboard `.bmc-canvas` 활용. Revenue Streams 후보 5개 Stage 05 수렴 대기.
- L2 03-analysis.md 3.6 CEO 톤 정정 + 3.7 heading 정합.

**완료 (5차 cycle — 3.5에서 우회 4유형 분리 + Feature Matrix 시각 정정)**:
- CEO 박음 — 우회 4유형 = 3.6 신규 sub-step (BMC→3.7, 판정→3.8 밀림)
- 3.6 내용 보완 — 목적·왜 필요·각 유형 정의·솔루션 톤·결과·출력 (4열 정의 표 박음)
- Feature Matrix 시각 정정 — `.matrix-cell` CSS 신규 (크기 통일 12px · 가운데 정렬 · 청록/황/흐림 색상). 모든 ●○◐ → `.matrix-cell.full/partial/none` span
- 노란 행 의미 명시 — *모든 경쟁자 흐림(미지원) = 시장 빈 자리(gap) = 우리 차별 후보 3축* (단편 세션 분산 · 졸음 대응 · 재시작 부담 절감)
- 본질 질문 ③ = 4 sub-step (3.3~3.6)
- 정정 5 파일: Skill · L2 03-analysis.md · L1 Dashboard 03 card · Process panel · Planning Phase

**완료 (4차 cycle — 3.3 단일 → 5 sub-step 쪼개기)**:
- CEO 박음 — 3.3 단일 stage → 5 sub-step:
  - 3.3 Positioning Map (③-a)
  - 3.4 Competitor Landscape Table (③-b)
  - 3.5 Feature Matrix + 우회 4유형 (③-c, 우회 4유형 묶음 = Agent 합리적 결정)
  - 3.6 BMC 1차 (④)
  - 3.7 cross-examine + 판정 (⑤)
- 본질 질문 ③ = 3 sub-step (포지셔닝 → 풍경 → 차별 피처) 확장
- Skill 본문 · L2 03-analysis.md heading · L1 Dashboard 03 card form-block 분리 · Process panel sub-step 재편 · Planning Phase line 정정 (3.1~3.7)

**완료 (3차 cycle — 축 선정 시스템화)**:
- Skill 3.3 sub-step 시스템화 박음 (3.3.A 후보 → 3.3.B CEO lock-in → 3.3.C 매트릭스 → 3.3.D CEO 검토)
- 보편 index default 10개 박음 (Skill·MEMORY 둘 다)
- CSS 시장 강도 크기 키움 (lg=22px·md=12px·sm=6px, 상중하 한눈에)
- Process & Policy 3.3 panel에 3.3.A~D sub-step 박음 + 보편 index default 박음
- **CEO 박음 (mobile-rosary)**: X축 = *제품 범위* (단일 ↔ 멀티 목적), Y축 = *가격 모델*
- 지역 suffix 정정 — [KR/EN/MULTI] → **[국가 · 사용 규모]** (예: [US·18M+]·[KR·N/A]·[VAT/MULTI·소량])
- 9 dot 재배치 — 좌상(eRosary)·우상(Hallow premium·Pray·Magnificat)·우하(Hallow free·Amen)·좌하(한국 앱·Memorare·Rosary Exp 경쟁 다수)
- MEMORY 갱신 — CEO 게이트 원칙 + 지역 suffix 형식 + 시스템화 강화 line
- L2 03-analysis.md 3.3 ASCII 정합 정정 (제품 범위 × 가격, 국가·규모 suffix)

**대기 (큐)**:
- **Stage 04 Ideation 진입** — 발산 mode. 솔루션 안 발산. 입력: 우리 갈 길(점진+영역 이식) · "어떻게 하면 ..." 질문 3~5 · 8분 8가지 아이디어 · 수익 모델 후보 5 · 다른 영역 가져올 것 (podcast·명상 앱·이슬람 묵주 진동). atelier-npi Skill Stage 04는 *잠정 박음* 상태 — 1차 구축 필요할 수도.
- **dashboard-ceo-tone 적용 유지** — 모든 신규 Dashboard·CEO 자료 평이 한국어 default.
- Stage 03 3.5 cross-examine + Pass/Hold/Kill 판정 — L2 자료 박혀 있음. L1 Dashboard render.
- Stage 04 Ideation 진입 — 책 4장 form 활용 (4-1 아이디어 발산 워크샵 · 4-2 피처 우선순위 · 4-3 솔루션 방향성).
- Reference/ 디렉토리 cleanup — `ch*-*.png`, `_pages/`, `_3장.txt`, `page-0?.png` 작업 잔여 파일 정리.

### 다음 세션 첫 행위

1. MEMORY 자동 로드 — 12개 memory (특히 신규 `book-frame-stage-mapping` · 기존 `persona-book-frame` · `render-self-check` · `project-card-tree-format`)
2. SESSION-HANDOFF.md read (이 파일)
3. Dashboard view ([type1-external-service.html](workflows/type1-external-service.html)) — Project 03 card 3.3 form 박힌 상태 확인
4. _meta.md ([idea/mobile-rosary/_meta.md](idea/mobile-rosary/_meta.md)) read — 3.3 ✓ history 박힘 확인
5. **3.4 BMC 진입** — L2 03-analysis.md 3.4 기존 자료 → L1 Dashboard render (BMC 9-block canvas 이미 .bmc-canvas CSS 박혀있음, Stage 03 4 블록만 채움 + 나머지 5 ⟨Stage 05⟩ pending).

### 핵심 lesson (이번 세션)

- **책 frame 장(chapter) ≠ atelier stage** — 책 *2장*(시장 리서치)에 박힌 포지셔닝·경쟁분석 form을 atelier *Stage 03* Analysis 자리에 박음. *form만 책 정합, stage 위치는 atelier 정의의 자유*. → MEMORY `book-frame-stage-mapping` commit. *3.4 BMC는 책에 없음 확인 → 자체 frame 박음 정당*.
- **책 form vs 자체 frame 충돌 시 책 form 우선 + 자체 frame = 보완** — 기존 L2 3.3 *풍경 표* (강점/약점/BM)는 책 form 아님. 책 *피처 매트릭스* 새로 박고, 풍경 표는 *③ 보완 위치*로 강등. 우회 4유형은 책에 없음 → *⑤ atelier 자체 frame* 명시 박음.
- **Reference PDF는 chapter당 별도 PDF + 이미지(vFlat 스캔)** — pdftotext 출력 0. pdftoppm으로 PNG 렌더 후 Read 도구 image 인식 정합. *poppler PATH 새 세션 미적용* → 직접 bin path 박아 처리.
- **Auto Mode 진입 시 CEO 박음 차단 X** — *책 frame 정합 X일 때 자체 frame 박음 vs 책 다른 form 인접 매핑* 선택 CEO 박음 받으려 했으나 Auto Mode 활성으로 합리적 결정(*책 form 정합 + 풍경 표 보완 위치*) 박고 진행. 정정 들어오면 그때 반영.

### 변경된 시스템 자료 (이번 세션)

| 파일 | 변경 |
|---|---|
| `workflows/type1-external-service.html` | Project 03 card 3.3 form-block 신규 박음 (positioning-plot + feature-matrix + 우회 4유형) + 상태 status `3.1·3.2·3.3 ✓` + Process panel 3.3 정정 (출처 line + 피처 매트릭스 sample form + Landscape table 보완 위치 + 우회 4유형 form) |
| `idea/mobile-rosary/03-analysis.md` | 3.3 책 frame 정합 line 박음 + ② 피처 매트릭스 신규 박음 + 풍경 표 ③ 위치 + 우회 4유형 ⑤ 위치 |
| `idea/mobile-rosary/_meta.md` | status·next-stage 갱신 + 2026-05-27 3.3 history 박음 |
| `idea-funnel.md` | 2026-05-27 3.3 entry 신규 + 3.2 재정정 line 추가 |
| MEMORY (`book-frame-stage-mapping.md`) | 1개 신규 박음 + MEMORY.md index 갱신 (11 → 12 memory) |
| Reference/ | chapter PDF → PNG 추출 잔여 파일 (cleanup pending) |

---

## 사용 규칙

### 매 세션 종료 의무 작업
1. **현재 작업 단위** — 완료/중단/진행 중 상태 명시
2. **대기 input** — 큐 박힌 자료 list
3. **다음 세션 첫 행위** — 즉시 진입할 자리
4. **핵심 lesson** — 이번 세션 발견 함정·통찰
5. **변경된 시스템 자료** — 갱신 list

이 파일 상단 *마지막 세션 종료* 섹션을 덮어쓰기.

### 매 세션 시작 의무 작업
1. SESSION-HANDOFF.md 의무 read
2. Dashboard 의무 view
3. decisions.md 최근 commit skim
4. (idea 진행 중이면) `idea/<slug>/_meta.md` read
5. 다음 세션 첫 행위 진입

→ atelier-npi Skill에 step으로 anchor (작업 5/5).
