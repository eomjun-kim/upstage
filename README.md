# upstage
* Solar LLM
Mini 계열
- 경량화 하면서 빠르게 처리하도록 설계된 고효율 모델
- 작은 연산 자원과 작은 비용으로 빠르게 반복적인 작업을 처리하는데 장점이 있음.
- 도구 호출, 정형 출력, 에이전트 작업등
- 최대 512K 토큰
- 빠른 속도로 대량 처리할 때
- 빠른 처리가 필요한 멀티턴이 필요한 곳

Pro 계열
- 대형 모델
- 복잡한 추론과 업무에서 처리할 수 있도록 함.
- 긴 문서 여러개를 한번에 다루는 곳
- 깊은 추론이 필요한 멀티턴이 필요한 곳
- 깊은 추론, 근거 부족시 불확실성 응답

플랫폼
- Upstage Studio

본 사업
- 본 PoC 에서는 Solar Mini 4 를 사용하여 구축함.
- 오케스트레이터가 질의 의도를 파악하여 어느 곳으로 분기를 시킬것인가를 정할 때에 
Solar Mini 4 를 사용하여 의도를 파악하여 알려줌.
- RAG 구축 : OCR(Upstage Document Parse) -> Chunking(LangChain 사용 또는 자체 정의 스크립트) -> Embeddings(Upstage Solar Embedding 2) -> Vector DB(PostgreSQL:pgvector 확장을 설치)
- 사용자 질의 응답 과정 : 사용자 -> 질문 -> 오케스트레이터 -> Solar Mini 4 -> 에이전트 라우팅 : 질의 의도 파악(Tool Calling), RAG 를 쓸지 말지 결정 -> 질문 벡터화 : Embedding, Vector DB) -> 질문 벡터와 DB 벡터값의 유사도 계산에 의한 N개의 문서 조각 추출 -> 재순위화(Re-ranking) -> 컨텍스트 결합 -> 프롬프트로 전달 -> 답변 생성 : 모델 추론 및 연산, 추론 강도 조절, JSON 과 같은 구조화된 출력 가능 -> Solar Mini 4 -> 오케스트레이터 -> 검증기 : 환각 검증(Groundedness Check), 개인정보 제거 -> Streaming 전송 -> 사용자 화면

[사용자 화면]
       1. 질문 입력
       2. 개인정보 마스킹 : 반드시
[백엔드 오케스트레이터 (LangGraph등 또는 코드)]
       3. 1차 LLM 호출: Solar Mini 4 
             -> 의도 파악 & 다중 Tool Calling 결정
             -> 검색어 최적화(Query Rewriting) : 각 RAG 의 특성에 맞게 질문 변환
                     - 법령용 법률 용어 변환
                     - 사례용 상황 키워드 추출
       4. 다중 RAG 파이프라인 병렬 실행 - 필요시
             [병렬 1] 법령 RAG 파이프라인
                 질문 벡터화(Embedding)
                  -> Vector DB 유사도 검색(Top-K) 
                  -> Re-ranking(Top-N)
             [병렬 2] 사례 기반 RAG 파이프라인
                 질문 벡터화(Embedding)
                  -> Vector DB 유사도 검색(Top-K) 
                  -> Re-ranking(Top-N)
             [결과 통합 및 분기]
                   [OK] : 5번
                   [Partial OK] : 일부만 확보된 근거만으로 5번 이동, 프롬프트에 부족한 영역 명시
                   [Fallback] : 쿼리 확장 후, 1회 통합 재시도 후에 관련 정보를 찾을 수 없습니다.
       5. 프롬프트 조립 -> 시스템 프롬프트 + 사용자 질문 + 재순위화된 [법령 컨텍스트] + 재순위화된 [사례 컨텍스트] 결합
       6. 2차 LLM 호출: Solar Mini 4 -> 추론 강도 조절 및 근거 기반 답변 생성 (Text 또는 JSON)
       7. 출력 및 검증 분기
             [속도 중심] 
                    -> 개인정보 마스킹 : 조건부 생략 및 복원
                    -> 실시간 Streaming 전송 
                    -> [사용자 화면] (백그라운드 환각 검증)
             [정확도 중심] 
                    -> 검증기(Groundedness Check) 통과 
                    -> 개인정보 마스킹 : 조건부 생략 및 복원
                    -> 답변 전송 
                    -> [사용자 화면]
