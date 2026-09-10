# 장효성 · AI Engineer

검색, 검증, 평가를 중심으로 AI 시스템을 설계합니다. 모델의 출력과 함께 실패 유형과 판단 경계를 다루며, 주로 Retrieval, LLM Evaluation, Guardrail, On-device AI, AI-native Workflow를 작업합니다.

## Selected Work

### Finance Verifier

금융 AI 답변을 Claim 단위로 분해하고, 잘못된 승인을 줄이기 위한 로컬 검증 서브에이전트입니다.

LLM Evaluation · SLM · vLLM · Failure Analysis  
[저장소 →](https://github.com/hyos0415/finance_verifier)

### FINeprint

사용자 조건과 선호를 반영해 예·적금을 비교·추천하고, 적용된 조건과 추천 근거를 보여주는 시스템입니다.

Financial AI · HITL · Local LLM · Evaluation  
[저장소 →](https://github.com/hyos0415/fineprint)

### Idea-autopsy

만들기 전에 기존 해결책을 탐색·판정하는 Claude Skill과, 판정문의 주장을 실제 도구 호출 로그와 대조하는 검증 Hook입니다.

AI-native Workflow · Tooling · Evaluation  
[저장소 →](https://github.com/hyos0415/idea-autopsy)

### ODQA

Sparse/Dense Hybrid Retrieval, RRF, Reranker를 결합하고 한국어 질의 특성을 반영한 검색 시스템입니다.

Retrieval · Reranking · Korean NLP  
[저장소 →](https://github.com/boostcampaitech8/pro-nlp-mrc-nlp-05/tree/develop)

## More Projects

### LLM / Agent

- [수능형 문제풀이 Agent RAG](https://github.com/boostcampaitech8/pro-nlp-generationfornlp-nlp-05/tree/feature/ver-1/src_ver1/web_wiki) — 외부 지식 필요 여부를 라우팅하고 Wikipedia 검색·리랭킹으로 근거 수집
- [ENE](https://github.com/boostcampaitech8/pro-nlp-finalproject-nlp-05) — MCP 도구 호출과 대화 기억 검색을 결합한 데스크톱 AI 비서
- [News Arena](https://github.com/hyos0415/KAG_LlamaIndex) — 뉴스 수집·Hybrid Retrieval·Knowledge Graph를 결합한 기사 초안 검증 파이프라인

### Modeling / Evaluation

- [Korean Financial & Legal Reranker PEFT](https://github.com/hyos0415/reranker_FT) — QLoRA·Hard Negative Mining 기반 파인튜닝과 Evaluation Audit 기록

### Vision / Embedded

- [Django_finalproject](https://github.com/dongju97/Django_finalproject) — YOLOv5로 업로드 이미지의 객체를 탐지하고 사용자 선택 카테고리와 대조하는 Django 웹 프로젝트

## Core Stack

- **Language** — Python
- **Modeling / LLM** — PyTorch · Hugging Face · PEFT
- **Retrieval / RAG / Agent** — Elasticsearch · ChromaDB · FAISS · LangChain · LangGraph
- **Knowledge Graph / Data** — Neo4j · PostgreSQL
- **Serving / Infra** — FastAPI · vLLM · llama.cpp · Docker · GCP · AWS

## How I Work

결과뿐 아니라 평가 기준, 실패 사례, 결론이 바뀐 이유를 저장소에 함께 남깁니다. 모델이 불안정한 영역은 Rule-based Guardrail이나 UX 경계로 분리합니다.

## Links

- Blog: [mooneoai.tistory.com](https://mooneoai.tistory.com/)
- Email: [jhsyo768@gmail.com](mailto:jhsyo768@gmail.com)
