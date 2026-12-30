# 벤치마크 계약 (초안)

fixtures는 직접 만든 4개 문서와 5개 질문이다. 단일-hop, multi-hop, 답변 불가를 포함하는 개발·계약 테스트만을 위한 데이터이며 실제 성능을 대표하지 않는다.

## 입력과 출력
- corpus.jsonl: id와 text. 질문 파일: id, question, answer (답변 불가 시 null), gold_doc_ids, answerable.
- 구현할 출력: question_id, answer, cited_doc_ids, retrieved_doc_ids (순서 유지), latency_ms, retrieval_calls, input/output tokens, model 및 설정.
- 참조 문서 ID가 corpus에 있는지, 중복 ID와 빈 text를 검증한다. 답변 불가에서는 근거 없는 답변 대신 명시적 거절을 요구한다.

## 단계별 직접 구현
1. JSONL의 typed dataclass, loader와 검증 테스트. 2. 고정 코퍼스에 대한 단순 lexical top-k 검색. 3. 로컬 LLM 응답과 인용 ID 검증. 4. 평가기. 5. 질의 분해, 반복 검색, 종료 조건을 갖춘 에이전트. 각 단계의 결과를 보존한다.
고급 Python 주제: dataclass와 type hints, Protocol로 retriever 교체, generators로 JSONL 처리, context manager, 예외 처리, async와 timeout, pytest 또는 표준 unittest, profiling.

## 비교 계획
B0: 검색 없는 LLM. B1: 단일 검색 + LLM. A1: 명시적 에이전트 검색. A2: latent 방법은 학습 자원과 레시피 확인 후. 동일 데이터 split, corpus, 모델 버전, chunking, prompt, decoding 설정과 하드웨어를 기록하고 차이가 있으면 명시한다. 에이전트의 검색 횟수·토큰 예산을 제한하고 실제 비용도 함께 보고한다.
검색: 질문별 gold 문서 중 top-k에 포함된 비율 Recall@k, 첫 gold의 역순위 MRR. 답변: 정규화 exact match와 token F1, 답변 불가 거절률. 인용 ID 유효성 및 claim 근거 일치율은 별도로 수동 검토한다. latency p50/p95, 검색 호출, 토큰, peak VRAM도 기록한다.
warmup 여부와 cold/warm 시간을 분리하고 반복 측정한다. 동일 질문별 paired 차이를 보고 실패 사례와 신뢰구간을 남긴다. 개발 fixture에서 튜닝한 뒤 별도 holdout을 고정한다. 미측정 값을 채우지 않는다.
확장 후보: MuSiQue multi-hop QA https://arxiv.org/abs/2108.00573. 원 출처와 라이선스 및 split을 확인한 후 가져오며 공개 데이터의 정답 누출을 피한다.
