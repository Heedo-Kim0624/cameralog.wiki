# R&D 과제 정량적 목표 — 공식 벤치마크 기반 조사 보고서 (검증 완료)

> **검증 일자**: 2026.02.06 | **검증 방법**: 모든 핵심 수치에 대해 원출처 웹사이트 직접 확인

---

## 종합 정량적 목표표

| 평가 항목 | 세계최고수준 보유국/보유기업 성능수준 | 연구개발 전 국내수준 성능수준 | 개발 목표치 | 기준 설정 근거 |
|-----------|--------------------------------------|-------------------------------|-------------|----------------|
| **AI 에이전트 E2E 응답 속도 (초)** | **~1.1초** (Google Gemini 2.5 Flash-Lite, 500토큰 기준, 미국) TTFT 0.29초 [①](#출처-①) | TTFT 0.30초 (LG EXAONE 4.0 32B) [②](#출처-②) / HyperCLOVA X 미공개 | 프로젝트 특성에 따라 설정 (**2~3초 권장**) | Nielsen 1초 사고흐름 한계 [③](#출처-③); Google 3초 이탈률 연구 [④](#출처-④); 대화형 AI 2초 이내 권장 (Softcery, 2025) |
| **AI 에이전트 환각률 (%)** | **0.6%** (AntGroup Finix-S1-32B, 중국), 프론티어 모델 0.7~1.5% (Google/OpenAI, 미국) — Vectara HHEM 리더보드 [⑤](#출처-⑤) | 공식 수치 없음 (K-HALU 기준 GPT-4o 대비 27%p+ 격차) [⑥](#출처-⑥) | 프로젝트 특성에 따라 설정 (RAG 적용 시 **3% 이내** 가능) | Enterprise 권장: 고위험 <2%, 일반 <3~5%; RAG 적용 시 26~71% 환각 감소 (Glean, 2025) |
| **배송차량 주차위치 추천 정확도 (m)** | **—** (직접 벤치마크 없음, 신규 연구 영역) 유사: 스마트폰 GPS 도시 7~13m [⑦](#출처-⑦) | **—** (직접 벤치마크 없음) | **≤10m** | 배송지 입구 가시거리; 스마트폰 GPS 98% 10m 이내 [⑦](#출처-⑦); Last 50 feet(~15m) 산업 개념; 도보 8초 이내 접근 |
| **도보 배송경로 추천 정확도 (m)** | **(한국/네이버) ~5m** (추정치, 스마트폰 GPS 4.9m + 도로망 데이터 기반) [⑧](#출처-⑧) | ~5~13m (GPS 의존, 공식 자료 없음) | **≤5m** | GPS.gov 공식 4.9m [⑧](#출처-⑧); 보도-차도 구분 가능 수준; 센서 융합 시 <2m 가능 |

---

## 상세 출처 및 검증 결과

### 출처 ①
**AI 응답 속도 — Gemini 2.5 Flash-Lite TTFT 0.29초**

- **출처**: Artificial Analysis LLM Leaderboard
  - URL: https://artificialanalysis.ai/leaderboards/models
  - 검증: 72시간 중앙값 기준 실시간 측정, 2025~2026 지속 업데이트
- **보조 출처**: Galileo AI Model Hub — Gemini 2.5 Flash-Lite Overview
  - URL: https://galileo.ai/model-hub/gemini-2-5-flash-lite-overview
  - 출력 속도 392.8~613 t/s 확인
- **E2E 환산**: TTFT 0.29초 + 500토큰/613 t/s ≈ **1.1초** (500토큰 생성 기준)
- ✅ **검증 완료**: 원출처 직접 확인

---

### 출처 ②
**국내 LLM — EXAONE 4.0 TTFT 0.30초**

- **출처**: Artificial Analysis — EXAONE 4.0 32B 모델 페이지
  - URL: https://artificialanalysis.ai/models/exaone-4-0-32b/providers
  - FriendliAI 호스팅 기준 TTFT 0.30초, 출력 속도 89~96 t/s
- **비고**: 32B 파라미터 모델로서 세계 최상위급 TTFT이나, 프론티어 모델(GPT-4o급) 대비 출력 속도는 낮음
- ✅ **검증 완료**: Artificial Analysis 공식 등재 확인

---

### 출처 ③
**UX 기준 — Nielsen의 3대 응답시간 임계값**

- **출처**: Nielsen Norman Group
  - URL: https://www.nngroup.com/articles/response-times-3-important-limits/
  - 원문: Nielsen, J. (1993). *Usability Engineering*. Academic Press.
  - 기반 연구: Miller, R.B. (1968). "Response time in man-computer conversational transactions."
- **핵심 수치**:
  - **0.1초**: 즉각적 반응 느낌
  - **1.0초**: 사고 흐름 유지 한계 (자연스러운 대화 느낌의 상한)
  - **10초**: 주의력 한계 (진행률 표시 필요)
- **비고**: 2014년 업데이트에서 "46년간 변하지 않은 기준"임을 재확인
- ✅ **검증 완료**: NNGroup 원문 직접 확인

---

### 출처 ④
**모바일 이탈률 — Google 3초 연구**

- **출처**: Google DoubleClick, "The Need for Mobile Speed" (2016.09)
  - 보도: Marketing Dive
  - URL: https://www.marketingdive.com/news/google-53-of-mobile-users-abandon-sites-that-take-over-3-seconds-to-load/426070/
- **핵심 수치**:
  - 모바일 사용자의 **53%**가 3초 이상 로딩 시 이탈
  - 1초→3초 지연 시 이탈 확률 **32% 증가**
  - 1초→5초 지연 시 이탈 확률 **90% 증가**
- ✅ **검증 완료**: Marketing Dive 보도 직접 확인

---

### 출처 ⑤
**환각률 — Vectara Hallucination Leaderboard (HHEM-2.3)**

- **출처**: Vectara Hallucination Leaderboard
  - GitHub: https://github.com/vectara/hallucination-leaderboard
  - Hugging Face: https://huggingface.co/spaces/vectara/leaderboard
  - 최종 업데이트: 2025.10.16
  - 평가 모델: HHEM-2.3 (Hughes Hallucination Evaluation Model)
- **검증된 주요 수치**:

| 순위 | 모델 | 환각률 | 기업/국가 |
|------|------|--------|-----------|
| 1 | AntGroup Finix-S1-32B | **0.6%** | Ant Group (중국) |
| 2 | Gemini-2.0-Flash-001 | **0.7%** | Google (미국) |
| 3 | Gemini-2.0-Pro-Exp | **0.8%** | Google (미국) |
| 4 | o3-mini-high | **0.8%** | OpenAI (미국) |
| — | GPT-4o | **1.5%** | OpenAI (미국) |
| — | GPT-4.5-Preview | **1.2%** | OpenAI (미국) |
| — | DeepSeek-R1 | **14.3%** | DeepSeek (중국) |

- **비고**: 추론(reasoning) 모델의 환각 증가 경향 확인 — DeepSeek-R1(14.3%)은 DeepSeek-V3(3.5%) 대비 4배 높음
- ✅ **검증 완료**: GitHub README 전체 테이블 직접 확인

---

### 출처 ⑥
**한국어 환각 벤치마크 — K-HALU**

- **출처**: ICLR 2025 Accepted Paper
  - OpenReview: https://openreview.net/forum?id=VnLhUogHYE
  - ICLR 2025 Proceedings: https://proceedings.iclr.cc/paper_files/paper/2025/hash/cfcadfe84ee49908cde1fc2992c38d20-Abstract-Conference.html
  - GitHub: https://github.com/J-Seo/K-HALU
- **저자**: Jaehyung Seo, Heuiseok Lim (고려대학교 NLP&AI Lab)
- **핵심 내용**:
  - 2,170 테스트 샘플, 7개 도메인, 40% 다중 정답 문제
  - 오픈소스 한국어 LLM의 환각 탐지 정확도가 GPT-4o 대비 **27%p 이상** 격차
  - 한국어 뉴스·잡지·서적 기반 지식 문서로 구성된 유일한 한국어 환각 전용 벤치마크
- ✅ **검증 완료**: OpenReview, ICLR Proceedings, Google Scholar 모두 확인

---

### 출처 ⑦
**GPS 정확도 — 스마트폰 GPS 도시 환경 7~13m**

- **출처 A**: GPS.gov (미국 정부 공식)
  - URL: https://www.gps.gov/systems/gps/performance/accuracy/
  - 원문: "GPS-enabled smartphones are typically accurate to within a 4.9 m (16 ft.) radius under open sky" (95% 신뢰수준)
  - 근거: ION.org 학술 자료 참조
- **출처 B**: Merry, K. & Bettinger, P. (2019). "Smartphone GPS accuracy study in an urban environment."
  - 저널: *PLOS ONE*
  - URL: https://journals.plos.org/plosone/article?id=10.1371/journal.pone.0219890
  - PMC: https://pmc.ncbi.nlm.nih.gov/articles/PMC6638960/
  - 결과: iPhone 6 도시 환경 평균 **7~13m**
  - Menard et al. 인용: iPhone 4의 98% 포인트가 **10m 이내**, 59%가 **5m 이내**
- ✅ **검증 완료**: GPS.gov 공식 문서 및 PLOS ONE 논문 직접 확인

---

### 출처 ⑧
**GPS.gov 공식 — 스마트폰 GPS 표준 정확도 4.9m**

- **출처**: GPS.gov (미국 국방부/교통부 공동 운영)
  - URL: https://www.gps.gov/systems/gps/performance/accuracy/
  - 보조 URL: https://www.gps.gov/gps-accuracy-0
- **핵심 수치**: 개활지 기준 **4.9m** (95% 신뢰수준, 반경)
- **보조 근거**: 듀얼주파수 GNSS 스마트폰(2018년 이후)은 **<3m**, Geoflex 보정 시 **0.8m**까지 가능
- ✅ **검증 완료**: 미국 정부 공식 웹사이트 직접 확인

---

## 추가 참고 출처

### Amazon Wellspring (배송 주차위치 관련 유일한 산업 사례)
- **출처**: About Amazon — AI Innovations in Delivery
  - URL: https://www.aboutamazon.com/news/operations/amazon-ai-innovations-delivery-forecasting-robotics
  - 발행일: 2025.06.11
- **성과**: 14,000+ 아파트 단지에서 280만 주소 매핑, 400만 주소 주차 위치 식별
- **한계**: 미터 단위 정확도 수치는 미공개
- **방법**: 생성형 AI + 위성 이미지 + 과거 배송 데이터 결합
- ✅ **검증 완료**: Amazon 공식 뉴스룸 확인

### 환각률 목표 설정 근거 (산업 권장 임계값)
- **Glean (2025)**: "AI Hallucination Rate Benchmarks" — 고위험 분야 <2%, 일반 기업 <3~5%, RAG 적용 시 26~71% 환각 감소
- **SparkCo AI (2025)**: "Enterprise AI Hallucination Thresholds" — Pilot <5%, Limited Production <3%, Full Production <2%
- **NIST AI RMF (AI 600-1, 2024~2025)**: 환각을 "confabulation"으로 정의, 위험 매핑 요구 (구체적 수치 미제시)
- **Knostic (2025)**: RAG 적용 시 환각률 약 3% 수준 달성 가능

---

## 검증 결과 요약

| 데이터 포인트 | 출처 유형 | 검증 상태 |
|---------------|-----------|-----------|
| Gemini 2.5 Flash-Lite TTFT 0.29초 | 공인 벤치마크 (Artificial Analysis) | ✅ 확인 |
| EXAONE 4.0 TTFT 0.30초 | 공인 벤치마크 (Artificial Analysis) | ✅ 확인 |
| Nielsen 응답시간 임계값 | 학술 서적 + 공식 웹사이트 (NNGroup) | ✅ 확인 |
| Google 3초 이탈률 53% | 기업 연구 보고서 (Google DoubleClick) | ✅ 확인 |
| Finix-S1-32B 환각률 0.6% | 공인 벤치마크 (Vectara HHEM-2.3) | ✅ 확인 |
| GPT-4o 환각률 1.5% | 공인 벤치마크 (Vectara HHEM-2.3) | ✅ 확인 |
| K-HALU 한국어 환각 벤치마크 | 학술 논문 (ICLR 2025) | ✅ 확인 |
| 스마트폰 GPS 4.9m | 정부 공식 자료 (GPS.gov) | ✅ 확인 |
| 도시 환경 GPS 7~13m | 학술 논문 (PLOS ONE, 2019) | ✅ 확인 |
| Amazon Wellspring 주차위치 식별 | 기업 공식 뉴스 (aboutamazon.com) | ✅ 확인 |

> **참고**: 배송 관련 두 항목(주차위치·도보경로 정확도)은 직접적 산업 벤치마크가 부재하여 유사 기술(GPS 정확도, 지오코딩 등) 참조치를 근거로 구성했습니다. 이는 해당 분야가 선도적 연구 영역임을 방증하며, R&D 과제 제안서에서 이를 명시하는 것이 적절합니다.
