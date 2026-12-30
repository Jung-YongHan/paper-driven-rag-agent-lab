# 학습 진행

갱신: 2026-12-30

## 현재
- [x] 최신 후보 선정: LatentRAG (NeurIPS 2026, v2 2026-10-25)
- [x] 서버 저장소와 Python 3.10 가상환경 준비
- [ ] 논문 초록, 그림, 방법과 실험을 읽고 질문에 답하기
- [ ] 개발 fixture로 단일 검색 RAG와 평가기 직접 구현
- [ ] 실험 조건을 고정하고 기준선 측정
- [ ] 명시적 agentic retrieval 구현 및 ablation
- [ ] LatentRAG 구현 가능 범위와 학습 자원 검증 후 실험

## 다음 행동
docs/papers/latent-rag.md의 질문을 풀고, benchmark/README.md의 데이터 계약을 읽은 뒤 src에 문서 로더와 baseline retriever부터 작성한다. 구현할 때 AI에 힌트 또는 별도의 답지를 요청한다.

## 기록 규칙
각 논문: 문제, 기존 연구, 핵심 아이디어, 실험·한계, 직접 설명, 구현과 검증을 기록한다. 각 실험: 가설, 데이터 버전, 모델과 설정, 코드 commit, 결과, 실패와 다음 행동을 experiments에 남긴다. 측정하지 않은 결과는 비워 둔다.
## AI Agent 트랙 (병렬)
- [x] 최신 출발점과 기초·평가 논문 선정: docs/papers/agent-orchestrated.md
- [ ] 논문의 문제, 기존 연구, 구성, 한계를 직접 정리
- [ ] ReAct 루프와 상태/도구/종료 조건 이해
- [ ] 동일 fixture와 로컬 LLM의 단일 검색 baseline 직접 구현 및 측정
- [ ] LangChain/LangGraph 도구 호출·반복 검색 서비스 직접 구현
- [ ] 동일 조건에서 정답, 근거, 호출, 실패, 지연 비교 및 실험 기록
다음: 두 논문을 읽고 공통 baseline부터 직접 작성한다. 결과는 아직 없다.
## 첫 구현 경로 (권장)
- [x] 기초 문헌 선정: docs/papers/foundations.md
- [ ] RAG(2020)와 ReAct(2022)의 배경 및 기존 연구 정리
- [ ] 단일 검색 baseline을 직접 만들고 fixture 평가기 직접 작성
- [ ] 도구 사용 Agent를 직접 구현해 동일 조건으로 비교
다음: 기초 논문을 읽고 baseline부터 작성한다. 최신 논문은 목표로 유지한다.
