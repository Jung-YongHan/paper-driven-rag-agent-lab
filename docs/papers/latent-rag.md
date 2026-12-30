# 첫 논문: LatentRAG

Yijia Zheng, Marcel Worring, Latent Reasoning and Retrieval for Efficient Agentic RAG, NeurIPS 2026. v1 2026-05-07, v2 2026-10-25: https://arxiv.org/abs/2605.08285

## 왜 이 논문인가
Agentic RAG는 복잡한 질문에 여러 번 생각하고 검색하지만 중간 생각과 질의를 토큰 단위로 생성하는 지연이 크다. LatentRAG는 명시적 자연어 대신 hidden state에서 잠재 thought와 subquery 토큰을 한 번의 forward pass로 만들고, LLM과 dense retriever의 잠재 공간을 정렬해 검색한다. 병렬 decoding으로 해석 가능성도 다룬다.
논문 초록은 7개 벤치마크에서 명시적 agentic 방법과 비슷한 성능 및 약 90% 추론 지연 감소를 보고한다. 이는 논문 설정에서의 주장이지 이 서버의 결과가 아니다.

## 범위와 한계
2026년의 최근 유망 방향 중 하나로 선택했다. 가장 핫하거나 최고라는 객관적 순위는 확인되지 않았다. 모델, 데이터, 학습·정렬 비용과 4090에서의 재현 가능성은 본문과 공개 자료를 읽고 확인한다. Ollama API만으로 hidden state 기반 학습을 재현했다고 주장하지 않는다.

## 필요한 배경을 역순으로
1. 명시적 agentic 검색: Agent-Orchestrated Adaptive RAG, 2026-06-04, https://arxiv.org/abs/2606.05658. 질의 분해, 반복 검색, 제한된 reflection을 비교한다. 논문은 구조화 도메인에서 개선을 보고하지만 multi-hop 순위 정밀도 저하와 reflection 지연도 보고한다.
2. 검색과 행동을 교차하는 ReAct: https://arxiv.org/abs/2210.03629
3. 단일 검색 RAG: Lewis et al., https://arxiv.org/abs/2005.11401. chunk, embedding, top-k, 근거와 생성의 관계를 익힌다.

## 직접 답할 질문
- 단일 검색, 명시적 multi-hop, 잠재 검색의 데이터 흐름과 지연 원인은 각각 무엇인가?
- latent query와 문서 벡터는 어떻게 정렬·학습되며 gradient는 어디로 흐르는가? 본문 그림과 수식을 근거로 설명하라.
- 생성 품질, 검색 recall, latency와 VRAM을 구분해 어떤 ablation으로 원인을 검증할 것인가?
- 논문 구현과 로컬 근사 구현의 차이 및 데이터·모델 라이선스, GPU 요구량은 무엇인가?

## 상태
선정 완료. 본문 정독, 모델·데이터·학습 레시피 확인, 구현 및 재현은 아직 미완료.
