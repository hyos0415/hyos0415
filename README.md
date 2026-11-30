# 장효성 · AI Engineer

AI 에이전트의 규칙과 검증을 설계하고, 새 모델은 실험으로 확인한 뒤 도입하는 엔지니어입니다.

**운영과 배포** Decision Radar 8주 운영 · Idea-autopsy 플러그인 배포 · Medical Mate 공개 데모 4주 운영 · nogo 서버 구축

## Core Stack

| 분야 | 기술 |
|---|---|
| 하네스 설계 | Claude Code, Codex |
| 에이전트 프레임워크 | LangChain, LangGraph |
| 로컬 추론, 양자화 | llama.cpp, GGUF |
| 파인튜닝 | QLoRA |
| 검색 | Learned Sparse Retrieval, Dense Retrieval, Hybrid Search |
| 데이터 파이프라인 | Airflow |
| 백엔드 | Python, FastAPI, Docker |

## Decision Radar

2026.09 ~ 현재 · [저장소 →](https://github.com/hyos0415/decision-radar-core)

**문제** 새 모델과 기법은 계속 나오지만, 무엇이 내 관심사와 프로젝트에 영향을 주는지 확인하기 어려웠음

![Decision Radar의 쪼갠 문제 6단계](assets/decision-radar-flow.png)

| 쪼갠 문제 | 어떻게 풀었나 |
|---|---|
| 관심사와 프로젝트 정하기 | 의존성 파일에서 쓰는 기술을 뽑아 맡은 역할(언어, 모델, 프레임워크, 유틸 등)에 따라 9등급으로 나눔 |
| 소식 모으기 | 릴리스, 벤더 변경 기록, 보안 공지, Hugging Face 새 모델, 인기 오픈소스, Hacker News 화제를 매주 모아 주차별로 보관하고 재현할 수 있게 함 |
| 영향 있는 소식 거르기 | 모델이 변화 종류를 분류하고 코드가 기술 등급과 대조함. 11월 셋째 주 3,094건을 30건으로 줄임 |
| 검색 방식 비교하기 | 질문을 5가지 유형으로 나누고 검색 14가지를 같은 정답으로 비교함. 유형마다 맞는 검색이 다름을 확인함 |
| 결정 초안 쓰기 | 에이전트가 근거와 다시 볼 조건을 담은 결정 기록 초안을 씀. 영향 범위는 코드가 채우고 채택은 사람이 정함 |
| 채택한 결정 실험하기 | 채택한 결정을 대상 프로젝트 사본에서 실험하고, 통과하면 브랜치와 draft PR을 올림 |

**결과** 레이더가 찾은 새 모델 Gemini 4를 Medical Mate 평가 88건으로 재 보고, 정확도는 같지만 7배 느리고 3~4배 비싸 도입을 보류함

**개발 방식** 마일스톤과 세부 목표로 나눠 루프를 돌린 하네스, 그래프 엔지니어링

## 그 밖의 프로젝트

- [**Medical Mate**](https://github.com/Medical-Mate/AI) 의사와 대화하듯 물어 진료 전 증상을 정리해 주는 서비스 (llama.cpp, LoRA)
- [**FINeprint**](https://github.com/hyos0415/fineprint) 광고 최고금리 대신 내가 실제로 받을 금리로 예적금을 비교하는 서비스 (llama.cpp, FastAPI)
- [**Finance Verifier**](https://github.com/hyos0415/finance_verifier) AI의 금융 답변이 맞는지 작은 모델로 다시 확인하는 검증기 (vLLM, Langfuse)
- [**Reranker Fine-tuning**](https://github.com/hyos0415/reranker_FT) 금융, 법률 질문에 맞는 문서를 검색 결과 위로 올리는 모델 (QLoRA)
- [**News Arena**](https://github.com/hyos0415/KAG_LlamaIndex) 기자가 쓴 기사 초안이 실제 보도와 맞는지 확인하는 도구 (Airflow, Elasticsearch, LangGraph)
- [**nogo**](https://github.com/Pleos-Project/nogo) 동승한 여행이 끝나면 운전자의 수고를 보여 주고 챙겨 줄 금액을 제안하는 차량용 앱 (팀 하네스, FastAPI)
- [**Idea-autopsy**](https://github.com/hyos0415/idea-autopsy) 새로 만들기 전에 기존 AI 기능이나 도구로 해결되는지 먼저 따져 주는 도구 (Claude Code Skills, Hooks)
- [**수능형 문제풀이 Agent**](https://github.com/boostcampaitech8/pro-nlp-generationfornlp-nlp-05/tree/feature/ver-1/src_ver1/web_wiki) 외부 지식이 필요한 문항만 Wikipedia 검색으로 보내는 라우팅 에이전트 (LangChain, LangGraph)
- [**ODQA**](https://github.com/boostcampaitech8/pro-nlp-mrc-nlp-05/tree/develop) 질문에 맞는 위키 문서를 찾는 한국어 질의응답 대회 프로젝트, 검색 단계 담당 (Hybrid Search, Reranker)
- [**tech-wiki-skills**](https://github.com/hyos0415/tech-wiki-skills) AI와 나눈 기술 조사를 근거가 표시된 카드와 팩트체크한 블로그 글로 잇는 스킬 모음 (Claude Code Skills)

## How I Work

1. 규칙과 검증을 설계합니다.
2. 새 모델은 실험으로 확인한 뒤 도입합니다.
3. 만든 것은 운영하며 고칩니다.

## 교육

- 원티드 AI Native 커리어캠프 1기
- NAVER Boostcamp AI Tech 8기 NLP
- 경기도청 GCP 기반 AI 인재양성 교육
- KB IT's Your Life 2기

## Links

- Blog: [mooneoai.tistory.com](https://mooneoai.tistory.com/)
- Email: [jhsyo768@gmail.com](mailto:jhsyo768@gmail.com)
