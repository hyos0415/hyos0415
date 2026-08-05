# 👋 안녕하세요, AI 엔지니어 장효성입니다.

현재 AI 모델의 효율적인 서빙과 최적화, 그리고 RAG 기술을 활용한 지식 기반 시스템 구축에 깊은 관심을 가지고 공부하고 있는 취업 준비생입니다. 단순한 모델 개발을 넘어, 시스템 전체의 파이프라인을 설계하고 문제를 해결하는 과정에서 즐거움을 느낍니다.

---

### 🛠 Tech Stacks

| Category     | Technologies                                                |
| ------------ | ------------------------------------------------------------ |
| **AI & ML**  | `LLM`, `RAG`                                                  |
| **Language** | `Python`                                                      |
| **Tools**    | `Git`, `LangGraph`, `LangChain`, `LlamaIndex`, `Langfuse`     |

---

### 🚀 Featured Projects

#### 1️⃣ [Boostcamp AI Tech] Open-Domain Question Answering

- **Description:** 한국어 MRC(Machine Reading Comprehension) 대회 환경에서 형태소 분석기(Kiwi), 개체명 인식(GLiNER), 지식 그래프(유의어 확장)를 결합한 Hybrid Retrieval과 추출 모델·생성 모델을 조합한 Compound AI Reader 시스템을 구축하여 정답 추출 성능(EM)을 극대화함.
- **Key Achievements:**
  * Retrieval: 97.5% (Top-5 Recall), 98.75% (Top-10 Recall)
  * Result: Private EM 71.11% (대회 2등), F1 81.68%
- **Link:** [pro-nlp-mrc-nlp-05](https://github.com/boostcampaitech8/pro-nlp-mrc-nlp-05/tree/develop)

#### 2️⃣ [Boostcamp AI Tech] 수능형 문제 풀이 Agent RAG

- **Description:** 수능형(지문·문항·선지 기반) 객관식 문제에서 외부 지식 필요 여부를 판별하고, 필요 시 Wikipedia API 기반 검색 및 리랭킹을 통해 근거를 수집하여 정답 선택의 일관성과 정확도를 향상시키는 Router RAG 파이프라인 설계.
- **Key Achievements:**
  * LangGraph 기반 라우터 RAG 설계
  * Accuracy: 80.68% → 82.20% (264문항 내부 평가 기준)
- **Link:** [pro-nlp-generationfornlp-nlp-05](https://github.com/boostcampaitech8/pro-nlp-generationfornlp-nlp-05/tree/feature/ver-1/src_ver1/web_wiki)

#### 3️⃣ [Personal Project] Korean Financial & Legal Reranker PEFT

- **Description:** AI-Hub 금융·법률 데이터를 활용해 한국어에 특화된 Reranker 모델을 QLoRA(PEFT) 기법으로 파인튜닝. 하드 네거티브 마이닝과 오답 사례 기반 증분 학습 파이프라인을 구축함.
- **Note:** ⚠️ 보고했던 성능 수치(Hit@1·MRR)는 평가 파이프라인 결함 4건이 확인되어 철회했습니다. 사유와 근거는 저장소의 `EVAL_AUDIT.md`에 기록되어 있습니다. 파인튜닝 파이프라인 구현 자체는 유효합니다.
- **Key Achievements:**
  * QLoRA 기반 2단계 증분 학습 파이프라인 구축 (1차 하드 네거티브 → 2차 오답 사례 타겟 학습)
  * 평가 코드 자체 감사로 결함 4건 특정, 재현 가능한 감사 기록 작성
- **Link:** [reranker_FT](https://github.com/hyos0415/reranker_FT)

#### 4️⃣ 뉴스 아레나(News Arena): 지능형 뉴스 RAG & KAG 파이프라인

- **Description:** 뉴스 RSS 수집부터 하이브리드 검색(Elasticsearch + ChromaDB), Neo4j 기반 지식 그래프 대조까지 결합한 엔드투엔드 뉴스 분석 엔진. 사용자 작성 기사 초안을 기존 지식 베이스와 대조해 사실 불일치를 탐지함.
- **Tech:** Apache Airflow, PostgreSQL, Elasticsearch, ChromaDB, Neo4j, LlamaIndex, LangChain
- **Focus:**
  * **엔드투엔드 파이프라인 자동화**: Airflow로 수집·정제·메타데이터 추출·하이브리드 스토어 동기화 자동화
  * **하이브리드 RAG (RRF)**: BM25와 Dense Vector 검색을 RRF로 결합
  * **지식 그래프 대조**: 지식 그래프 트리플 대조로 초안-검증소스 간 사실 불일치(Contradiction) 탐지
  * **설계 사후 검증 (2026.08)**: 지식 그래프 도입 근거였던 가설이 구현 시점에 한 번도 측정되지 않았음을 확인하고, 소거법으로 그래프 조각화 원인을 재검증. 8개 지표 중 7개를 사후 스크립트로 재현
- **Link:** [KAG_LlamaIndex](https://github.com/hyos0415/KAG_LlamaIndex)

---

### ✍️ Recent Interests & Learning

"단순한 명령 수행을 넘어, 자율적으로 문제를 분해하고 루프를 돌며 최적의 해를 찾는 'AI Agent' 구축에 집중합니다."

- **🔄 Recursive Language Models**: 복잡한 태스크를 하위 단위로 재귀적으로 분해하고, 자기 피드백을 통해 결과물을 정제하는 에이전트 워크플로우 설계
- **🧠 Graph RAG**: 비정형 데이터 간의 관계를 구조화하여, 에이전트가 단편적인 검색을 넘어 논리적 맥락을 파악할 수 있는 지식 베이스 구축
- **🏗️ Data Pipeline for Agents**: 에이전트가 실시간 정보를 지속적으로 학습하고 활용할 수 있도록 RSS·Web Scraping 기반의 자동화된 데이터 파이프라인(ETL) 최적화
- **🛠️ Agentic Workflow**: 유연한 도구 호출(Tool use)과 오류 자가 수정(Self-correction) 메커니즘을 통한 신뢰성 높은 자율 에이전트 아키텍처 연구

---

### 📫 Contact Me

- **Email:** jhsyo768@gmail.com
