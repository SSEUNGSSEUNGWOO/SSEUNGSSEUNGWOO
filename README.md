<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner.svg?v=20261229">
  <img src="assets/banner-light.svg?v=20261229" width="100%" alt="Seungwoo Jang — 현업 요구사항을 분석하고, AI · 업무 시스템으로 바꿉니다. 교육 · 공공조달 · 영업 3개 도메인, 운영 시스템 4개, 컴퓨터과학 전공. 운영 집계: 조달핏 30일 방문자 16,921명, 지원 8,180건, 수료 1,449명, 동시 응시 108명.">
</picture>

<img src="assets/sections/roles.svg?v=20261229" width="100%" alt="기획·운영 × AI·시스템 엔지니어링. 현업 요구사항 정리·업무 절차 설계, 공공 AI 교육 사업 선발·교육·인증평가 운영, 운영 담당자 10명 이상이 쓰는 시스템. 교육·조달·영업 3개 도메인 시스템, 임베딩 매칭·LLM 파이프라인 설계, 구현은 AI 코딩 도구로 하고 설계와 검증은 직접.">

<img src="assets/sections/projects-header.svg?v=20261229" width="100%" alt="01 Projects — 공공조달·교육 운영·평가·영업 5개 시스템">

<table width="100%">
  <tr>
    <td>
      <a href="https://jodalfit.co.kr"><img src="assets/cards/jodalfit.svg?v=20261229" width="100%" alt="조달핏 — 회사 이름 하나로 검토할 만한 나라장터 입찰공고 20건을 추린다. 운영 중. 개인 서비스, 2026.05 ~ 현재, 기획·설계·검증·운영. 30일 방문자 16,921명, 가입 회원 142명, 화면 20건 안에 실제 낙찰 공고가 든 비율 59%."></a>
      <b><a href="https://github.com/SSEUNGSSEUNGWOO/jodalfit-casestudy">조달핏</a></b> · <a href="https://jodalfit.co.kr">jodalfit.co.kr</a> — 담당자가 매일 나라장터를 뒤져 "우리가 낼 수 있는 공고"를 골라내던 일을 대신한다. 키워드 알림(<a href="https://github.com/SSEUNGSSEUNGWOO/g2b-monitor">g2b-monitor</a>)으로 시작해 등록업종·공급물품·수주이력 임베딩 매칭으로 바꿨고, 면허·지역 자격은 점수가 아니라 제외로 처리한다. 추천을 바꿀 때마다 회사 3,000곳을 과거 세 시점으로 되돌려 실제 낙찰 공고가 들어 있었는지 센다. 운영 중인 서비스라 소스는 비공개이고, 결정 근거는 <a href="https://github.com/SSEUNGSSEUNGWOO/jodalfit-casestudy/blob/main/docs/decisions.md">설계 결정 기록</a>.
    </td>
  </tr>
</table>

<table width="100%">
  <tr>
    <td>
      <a href="https://github.com/SSEUNGSSEUNGWOO/ems-casestudy"><img src="assets/cards/kbrain-ems.svg" width="100%" alt="교육 운영 시스템 — 모집부터 수료·결과보고까지 교육 운영 데이터를 한 시스템에서 관리. 운영 중. 발주처 행안부·NIA AI 챔피언 사업, 2026.04 ~ 현재, 요구분석·설계·개발·운영. 기수 41, 지원 8,180, 수료 1,449 (2026년 도입 후 집계, 이관 없음)."></a>
      <b><a href="https://github.com/SSEUNGSSEUNGWOO/ems-casestudy">교육 운영 시스템</a></b> — 엑셀·구글폼으로 운영하던 교육 사업이 기수·운영자 모두 늘면서 한 시스템으로 옮겼다. 서술형 활용계획 채점에 LLM을 쓰되 1차 보조 채점 + 운영자 최종 승인으로 한정했다. 소스는 회사 자산이라 비공개이고, 결정 근거는 <a href="https://github.com/SSEUNGSSEUNGWOO/ems-casestudy/blob/main/docs/decisions.md">설계 결정 기록</a>.
    </td>
  </tr>
</table>

<table width="100%">
  <tr>
    <td>
      <a href="https://github.com/SSEUNGSSEUNGWOO/cbt-casestudy"><img src="assets/cards/kbrain-cert.svg" width="100%" alt="인증평가 CBT — 문항 관리·시험 진행·실시간 감독·결과 내보내기를 통합한 자체 구축 CBT. 운영 중. AI 챔피언 인증평가, 2026.07 ~ 현재, 요구분석·설계·개발·운영. 최대 동시 응시 108, 누적 응시 1,466 (실시험 운영 집계)."></a>
      <b><a href="https://github.com/SSEUNGSSEUNGWOO/cbt-casestudy">인증평가 CBT</a></b> — 외부 코드로 운영하던 인증평가에서 반복된 문제(감독 오탐, 정답 노출, 점수 표기, 타이머)를 설계 단계에서 다르게 풀었다. 실시간 화상 감독과 응시 녹화까지 한 시스템에서 처리한다. 결정 근거는 <a href="https://github.com/SSEUNGSSEUNGWOO/cbt-casestudy/blob/main/docs/decisions.md">설계 결정 기록</a>.
    </td>
  </tr>
</table>

<table width="100%">
  <tr valign="top">
    <td width="50%">
      <a href="https://daeasy.co.kr"><img src="assets/cards/daeasy.svg" width="100%" alt="DAEASY — 기업·공공기관 교육 문의를 받는 B2B 영업 채널. 과정·사례·인사이트·AI 체험관의 모든 동선이 교육 문의로 모인다. 고객 회원, 역할 기반 어드민, 콘텐츠 자동 발행 2종. 운영 중."></a>
      <b><a href="https://github.com/SSEUNGSSEUNGWOO/daeasy-casestudy">DAEASY</a></b> · <a href="https://daeasy.co.kr">daeasy.co.kr</a> — 문의가 목적인 사이트. 과정·사례·인사이트·AI 체험관이 전부 문의로 이어지고, 고객 회원·어드민·자동 발행 2종을 한 저장소에서 운영한다. 자동 발행은 작성(claude)과 평가(codex)를 다른 모델에 맡기고 합격 판정은 코드가 한다. 결정 근거는 <a href="https://github.com/SSEUNGSSEUNGWOO/daeasy-casestudy/blob/main/docs/decisions.md">설계 결정 기록</a>.
    </td>
    <td width="50%">
      <a href="https://github.com/SSEUNGSSEUNGWOO/agent-pipeline"><img src="assets/cards/agent-pipeline.svg" width="100%" alt="Agent Pipeline — 검토자가 통과시킬 때까지 작업 → 검토 → 수정을 반복하는 오케스트레이터. 2026.03 ~."></a>
      <b><a href="https://github.com/SSEUNGSSEUNGWOO/agent-pipeline">Agent Pipeline</a></b> — 단계를 선언하면 Critic이 PASS를 낼 때까지 루프를 돌린다. 도메인은 프롬프트 md에만, 매 호출 새 세션. <a href="https://github.com/SSEUNGSSEUNGWOO/AX-team">AX Team</a>(에이전트 6명 토론 시뮬레이터)의 한계 분석에서 출발.
    </td>
  </tr>
</table>

<b>AI · ML 실험</b><br>
<a href="https://github.com/SSEUNGSSEUNGWOO/newszips">newszips</a> — KLUE-BERT를 파인튜닝해 뉴스를 6개 분야로 분류하고, TF-IDF 핵심어 → 요약 → t-SNE 시각화까지 잇는 파이프라인<br>
<a href="https://github.com/SSEUNGSSEUNGWOO/Alpha-agents">Alpha Agents</a> — LangGraph로 분석 → 예측 → 리스크 → 실행을 잇고, XGBoost 모델을 시간순 분할로 학습 · 주간 재학습<br>
<a href="https://github.com/SSEUNGSSEUNGWOO/rag">rag</a> — 청킹 6종 × 임베딩 2종으로 문서를 넣고, 벡터 + BM25 결합 검색과 리랭커까지 구현 (품질 평가는 미완)<br>
<a href="https://github.com/SSEUNGSSEUNGWOO/AX-team">AX Team</a> — 성향이 다른 에이전트 6명의 토론 · 투표 · 합의 시뮬레이터<br>
<a href="https://github.com/SSEUNGSSEUNGWOO/diabetes-food-detection">diabetes-food-detection</a> — DETR 객체 탐지 end-to-end<br>
<sub>아카이브. 모델을 직접 학습시키고 돌려 본 기록이라 남겨 둔다.</sub>

<img src="assets/sections/think.svg?v=20261229" width="100%" alt="How I work. 01 현업 요구사항을 정리하고, 구현 후 운영 담당자와 업무 흐름을 검증한다. 02 주요 설계 결정과 운영 절차를 문서화하고 변경 시 갱신한다. 03 실데이터로 가설을 검증하고 결과에 따라 기능 범위와 설계를 조정한다. 04 운영 중 확인된 오류를 회귀 테스트에 반영한다. 조달핏 화면 검사 18종, CBT E2E 64개.">

<img src="assets/sections/stack.svg?v=20261229" width="100%" alt="Stack. 운영 중 서비스·AI: Python, TypeScript, Next.js, FastAPI, PostgreSQL·pgvector, Gemini 임베딩, Claude API, 임베딩 매칭. AI·NLP 실험: KLUE-BERT 파인튜닝, XGBoost, LangGraph, 하이브리드 검색·RRF, 리랭커, Multi-agent. 배포·운영: Vercel, Railway, GitHub Actions, Supabase, Daily, Playwright, Bun·uv.">

<a href="mailto:jansseung@gmail.com"><img src="assets/sections/where.svg" width="100%" alt="Where. 케이브레인컴퍼니 공공AI센터 HRD사업실 주임. 강원대학교 컴퓨터과학전공. jansseung@gmail.com"></a>
