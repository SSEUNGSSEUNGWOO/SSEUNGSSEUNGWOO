# 장승우 · Seungwoo Jang

현업 요구사항을 분석해 AI · 업무 시스템으로 만들고 운영합니다.

공공 AI 교육 사업을 운영하면서, 그 운영에 쓰는 시스템을 만들었습니다. 구현은 AI 코딩 도구로 하고 문제 정의 · 설계 판단 · 검증 · 운영은 직접 합니다.

## 만들어 운영한 것

<table>
  <tr valign="top">
    <td width="50%">
      <a href="https://jodalfit.co.kr"><img src="assets/jodalfit.png" width="100%" alt="조달핏 첫 화면"></a>
      <b><a href="https://github.com/SSEUNGSSEUNGWOO/jodalfit-casestudy">조달핏</a></b> · <a href="https://jodalfit.co.kr">jodalfit.co.kr</a><br>
      회사 이름만 넣으면 검토할 만한 나라장터 입찰공고를 추려 주는 추천 서비스.<br>
      <sub>30일 방문자 약 1.7만 명 · 가입 190여 명 (2026.12 기준) · 개인 서비스 · 2026.05 ~</sub>
    </td>
    <td width="50%">
      <a href="https://public-ai.kr"><img src="assets/cbt.png" width="100%" alt="Public-AI 첫 화면"></a>
      <b><a href="https://github.com/SSEUNGSSEUNGWOO/cbt-casestudy">Public-AI</a></b> · <a href="https://public-ai.kr">public-ai.kr</a><br>
      출제부터 실시간 화상 감독 · 채점까지, 온라인 시험을 한곳에서 치르는 평가 플랫폼.<br>
      <sub>최대 동시 응시 108명 · 누적 1,466명 · 2026.07 ~</sub>
    </td>
  </tr>
  <tr valign="top">
    <td width="50%">
      <a href="https://github.com/SSEUNGSSEUNGWOO/ems-casestudy"><img src="assets/ems.png" width="100%" alt="교육 운영 시스템 대시보드"></a>
      <b><a href="https://github.com/SSEUNGSSEUNGWOO/ems-casestudy">교육 운영 시스템</a></b><br>
      모집부터 수료 · 결과보고까지, 교육 사업 운영을 한곳에서 처리하는 시스템.<br>
      <sub>기수 41개 · 지원 8,180건 · 수료 1,449명 · 행안부 · NIA AI 챔피언 사업 · 2026.04 ~</sub>
    </td>
    <td width="50%">
      <a href="https://daeasy.co.kr"><img src="assets/daeasy.png" width="100%" alt="DAEASY 첫 화면"></a>
      <b><a href="https://github.com/SSEUNGSSEUNGWOO/daeasy-casestudy">DAEASY</a></b> · <a href="https://daeasy.co.kr">daeasy.co.kr</a><br>
      인사이트 글을 자동으로 발행해 교육 문의를 받는 B2B 사이트.<br>
      <sub>인사이트 83편 자동 발행 · 레터 14호 발송 (2026.12 기준) · 2026.05 ~</sub>
    </td>
  </tr>
  <tr valign="top">
    <td width="50%">
      <a href="https://github.com/SSEUNGSSEUNGWOO/agent-pipeline"><img src="assets/agent-pipeline.svg" width="100%" alt="Agent Pipeline — 작업, 검토, 수정을 검토자가 통과시킬 때까지 반복"></a>
      <b><a href="https://github.com/SSEUNGSSEUNGWOO/agent-pipeline">Agent Pipeline</a></b><br>
      검토자가 통과시킬 때까지 작업 → 검토 → 수정을 반복시키는 에이전트 실행기.<br>
      <sub>개인 도구 · 2026.03 ~</sub>
    </td>
    <td width="50%">
      <b>소스 공개 범위</b><br>
      조달핏은 운영 중인 서비스라, 교육 운영 시스템 · CBT · DAEASY는 회사 자산이라 소스가 비공개입니다. 대신 각 사례 문서에 배경 · 설계 결정 · 트레이드오프 · 남은 과제를 적어 두었습니다. 코드는 면접에서 화면 공유로 설명할 수 있습니다.<br><br>
      Agent Pipeline과 아래 실험 저장소는 코드가 공개돼 있습니다.
    </td>
  </tr>
</table>

## AI · ML 실험

- [newszips](https://github.com/SSEUNGSSEUNGWOO/newszips) — KLUE-BERT를 파인튜닝해 뉴스를 6개 분야로 분류하고, TF-IDF 핵심어 → 요약 → t-SNE 시각화까지 잇는 파이프라인
- [Alpha Agents](https://github.com/SSEUNGSSEUNGWOO/Alpha-agents) — LangGraph로 분석 → 예측 → 리스크 → 실행을 잇고, XGBoost 모델을 시간순 분할로 학습 · 주간 재학습
- [rag](https://github.com/SSEUNGSSEUNGWOO/rag) — 청킹 6종 × 임베딩 2종으로 문서를 넣고, 벡터 + BM25 결합 검색과 리랭커까지 구현 (품질 평가는 미완)
- [AX Team](https://github.com/SSEUNGSSEUNGWOO/AX-team) — 성향이 다른 에이전트 6명의 토론 · 투표 · 합의 시뮬레이터
- [diabetes-food-detection](https://github.com/SSEUNGSSEUNGWOO/diabetes-food-detection) — DETR 객체 탐지 end-to-end
- [댕슐랭 견종 분류](https://github.com/NeuRack4/dog-classifier-models) — 5인 팀 프로젝트의 AI 서비스 담당. 전이학습으로 백본 3종을 같은 조건에서 비교해 120종 분류 검증 정확도 77.9% → 86.9%, GradCAM으로 판단 근거 시각화

아카이브입니다. 모델을 직접 학습시키고 돌려 본 기록이라 남겨 둡니다.

## 일하는 방식

1. 현업 요구사항을 정리하고, 만든 뒤 운영 담당자와 업무 흐름을 검증합니다.
2. 설계 결정과 운영 절차를 문서로 남기고, 바뀌면 갱신합니다.
3. 실데이터로 가설을 재고, 결과에 따라 범위와 설계를 바꿉니다. 조달핏은 수주 이력 중심 설계가 실데이터 매칭 1.1%로 나와 업종 중심으로 바꿨습니다.
4. 운영 중에 확인된 오류는 회귀 테스트에 넣습니다.

## 스택

- **서비스** — Python · TypeScript · Next.js · FastAPI · PostgreSQL (pgvector) · Supabase
- **AI** — 임베딩 매칭 (Gemini) · Claude API · LLM 평가 파이프라인 · KLUE-BERT 파인튜닝 · LangGraph
- **운영** — Vercel · Railway · GitHub Actions · Playwright · PostHog · Sentry

## 연락

jansseung@gmail.com · 강원대학교 컴퓨터과학전공 · 케이브레인컴퍼니 공공AI센터 HRD사업실
