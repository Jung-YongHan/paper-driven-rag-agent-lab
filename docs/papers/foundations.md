# 첫 구현을 위한 기초 논문
- Lewis et al., Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks (2020): https://arxiv.org/abs/2005.11401
- Yao et al., ReAct: Synergizing Reasoning and Acting in Language Models (2022): https://arxiv.org/abs/2210.03629
## 배경과 차이
RAG는 파라미터에만 저장한 지식의 갱신·출처 문제를 외부 문서 검색과 생성의 결합으로 다룬다. 원 논문은 dense retriever와 생성기를 결합해 검색 문서를 잠재 변수로 다루며 RAG-Sequence와 RAG-Token을 비교한다.
ReAct는 추론과 행동 및 환경 관측을 교차한다. 고정 검색 파이프라인과 달리 관측 후 다음 행동을 선택한다. LangGraph는 이 루프를 표현할 구현 도구이지 논문 자체가 아니다.
## 직접 해보기
1. 두 논문에서 문제, 기존 연구, 입력/출력, 실험과 한계를 정리한다. docs/papers/latent-rag.md의 최신 목표와 연결한다.
2. 합성 corpus를 검색해 Ollama에 전달하고 근거 ID와 답을 반환하는 최소 baseline을 직접 작성한다. 원 논문의 학습·확률적 marginalization을 생략하므로 이는 영감을 받은 baseline이지 논문 재현이 아니다.
3. ReAct식 도구 호출과 관측을 LangChain/LangGraph로 직접 추가한다. 도구 호출 제한, 실패 처리와 종료 조건을 테스트한다.
4. 동일 데이터, 모델과 설정으로 정답·근거 recall·보류·호출 수·지연을 비교하고 experiments/template.md에 기록한다. 이후 Agent-Orchestrated와 LatentRAG의 차이를 한 요소씩 적용한다.
