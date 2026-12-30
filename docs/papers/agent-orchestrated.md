# AI Agent 트랙: Agent-Orchestrated Adaptive RAG
- 최신 논문: https://arxiv.org/html/2606.05658v1 (2026-06)
- 평가 관점: PeakBench https://arxiv.org/abs/2608.24509 (2026-08)
- 필요한 기초: ReAct https://arxiv.org/abs/2210.03629 (2022)
- 평가: PeakBench https://arxiv.org/abs/2608.24509 (2026-08). 기초: ReAct https://arxiv.org/abs/2210.03629 (2022).
고정된 한 번의 검색은 복잡한 질문의 중간 근거를 놓칠 수 있다. 논문은 질문 분해, 반복 검색, 제한된 reflection으로 경로를 조정한다. 상태와 종료 조건이 필요하며 지연도 증가한다. 구조화 도메인 개선과 multi-hop 순위 악화를 모두 보고하므로 로컬 결과로 일반화하지 않는다.
PeakBench는 구현 기법이 아니라 도구 워크플로 평가다. 논리적 의존성 계획과 자원 제약 하의 스케줄링을 분리한다. 현재 fixture는 PeakBench 재현이 아니다.
1. 최신 논문의 문제, 기존 기법, 구성, 비교군, 결과와 한계를 직접 정리한다. 2. ReAct의 reasoning/action/observation 루프와 고정 RAG의 차이를 설명한다.
3. 같은 모델과 데이터로 단일 검색 baseline을 직접 작성한다. 근거 ID를 포함하고 근거 없으면 답을 보류한다.
4. LangChain 도구와 LangGraph 상태, 검색/판단/답변 노드, 조건부 간선과 최대 호출 횟수를 직접 구현한다. 도구 인자, 관측, 에러, 종료 이유를 기록한다.
5. 동일 질문에서 정답, 근거 recall, 호출 수, 실패, 지연을 비교한다. 단일 검색 → 반복 검색 → 제한 reflection 순으로 한 요소씩 ablation한다.
6. 고급 Python: 타입 힌트, dataclass/Protocol, 예외, 비동기, 테스트를 각 단계에서 직접 적용한다. AI의 답지는 학습자가 요청할 때 참고한다.
