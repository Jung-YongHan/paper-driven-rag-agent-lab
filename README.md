# Paper-Driven RAG & Agent Lab

논문을 최신 방향에서 읽고 필요한 기초로 내려가며 직접 구현하는 학습 실험실.
서비스와 평가 코드는 학습자가 직접 작성한다. AI는 요청 시 힌트와 답지를 제공한다.

## 지금 시작
1. PROGRESS.md와 docs/papers/latent-rag.md를 읽는다.
2. Cursor에서 SSH로 이 폴더를 열고 .venv/bin/python을 인터프리터로 선택한다.
3. 터미널에서 source .venv/bin/activate 후 python --version, ollama list를 확인한다.
4. benchmark/README.md의 개발용 데이터로 단일 검색 기준선을 직접 구현한다.
5. 같은 조건으로 에이전트 검색과 LatentRAG를 비교하고 기록한다.

## 환경과 구조
Python 3.10 가상환경은 로컬에만 있다. 기존 qwen3:8b를 기준 모델 후보로 사용한다.
Ollama는 127.0.0.1:11434에서 사용자 프로세스로 실행한다. 중지되었다면 서버 터미널에서 ollama serve를 실행한다.
추가 패키지나 모델은 자동으로 다운로드하지 않는다. GPU와 디스크 여유를 확인한다.
docs/papers는 논문 노트, benchmark는 평가 설계와 합성 fixture, src와 tests는 직접 작성할 자리다.
개발 fixture는 정답이 공개되어 있어 성능 주장을 위한 테스트셋이 아니다.
비공개 문서, credentials, 모델, 인덱스와 로그는 공개 저장소에 올리지 않는다.
## 병렬 학습: RAG + AI Agent
RAG는 docs/papers/latent-rag.md, Agent는 docs/papers/agent-orchestrated.md에서 시작한다. 최신 논문을 읽고 필요한 기초로 내려가며, 동일한 로컬 모델과 fixture로 baseline부터 비교한다. PROGRESS.md에 현재/다음 단계를 기록한다.
LangChain/LangGraph와 Ollama 연동은 학습자가 직접 작성하는 서비스의 도구다. 코드는 제공하지 않았으며 벤치마크 fixture는 작은 합성 smoke test이지 성능 주장을 위한 평가셋이 아니다.
## 권장 구현 순서
최신 논문으로 목적을 파악한 뒤, 첫 구현은 docs/papers/foundations.md의 RAG(2020)와 ReAct(2022)에서 시작한다. 간단한 baseline → 도구를 쓰는 Agent → 최신 기법 순서로 동일 조건에서 비교한다. 먼저 만든 단순 baseline은 원 논문 재현이 아니다.
## 환경 재현
Python 3.10 가상환경에 LangChain, LangGraph, langchain-ollama를 설치한다. 새 환경에서는 python3 -m venv .venv 후 source .venv/bin/activate, python -m pip install -r requirements-lock.txt를 실행한다. Ollama와 모델은 별도이며 기존 로컬 모델을 사용한다.
