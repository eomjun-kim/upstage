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
       예,
"내 주민번호는 900101-1234567이고 이름은 홍길동인데, 연말정산 부양가족 공제 한도가 얼마야? 내 작년 소득도 조회해줘."
       2. 개인정보 마스킹 : 반드시
              - 세션 토큰은 마스킹 대상 제외, 별도 Context 객체로 분리 전달
       예,
{
  "masked_query": "내 주민번호는 [SSN_1]이고 이름은 [NAME_1]인데, 연말정산 부양가족 공제 한도가 얼마야? 내 작년 소득도 조회해줘.",
  "pii_map": {
    "[SSN_1]": "900101-1234567",
    "[NAME_1]": "홍길동"
  },
  "auth_token": "Bearer eyJhbGciOiJIUzI1NiIsInR...",
  "menu_id": "TAX_2026_01",
  "mode": "accuracy"
}

[백엔드 오케스트레이터 (LangGraph등 또는 코드)]
       2.5. 실행 컨텍스트(RunnableConfig / State) 초기화
       2.9. 메뉴 라우팅용 경량 Vector 검색
             - pgvector 기반 경량 벡터 인덱스는 원본 데이터와 분리되어 있으므로, 메뉴 변경 시 원본 DB 이벤트를 감지하여 임베딩을 재생성하고 벡터 테이블에 Upsert 또는 Soft Delete 처리하는 비동기 파이프라인으로 동기화해야 함.
       3. 1차 LLM 호출: Solar Mini 4 
             -> 의도 파악 & 다중 Tool Calling 결정
             -> 검색어 최적화(Query Rewriting) : 각 RAG 의 특성에 맞게 질문 변환
                     - 법령용 법률 용어 변환
                     - 사례용 상황 키워드 추출
             -> API 호출을 위한 JSON 스키마 추출(Tool Calling 인자) 하도록 프롬프트와 Tool 정의 추가
                     - 입력된 스키마의 description을 읽고 스스로 호출 여부와 인자를 결정
                     - 호출 트리거 조건을 구체적으로 적어야 함
                     - 여러 RAG와 API가 공존할 때, LLM이 헷갈리지 않도록 우선순위와 병렬 호출 기준을 시스템 프롬프트에 명시
                     - 데이터 성격에 따른 분기: "정적인 법령·판례는 RAG를 사용하고, 사용자별 실시간 상태나 계산이 필요한 경우에만 API를 호출하라"는 원칙을 부여함
                     - 동시 호출 허용: "질문에 법령 해석과 실시간 조회가 모두 필요하면, 검색 쿼리 생성과 API Tool Calling을 동시에 수행하라"고 지시함
                     - Tool 정의나 프롬프트에 "필수 인자가 없으면 API를 호출하지 않고, 2차 LLM이 사용자에게 사건번호를 되묻도록 유도한다"는 규칙을 넣음
                     예,
A. Tool JSON Schema 예시 (어느 때에 + 어떤 인자로)
{
  "type": "function",
  "function": {
    "name": "get_real_time_interest_rate",
    "description": "법정 이자율이나 현재 시점의 지연손해금률, 최신 공시지가 등 '실시간 변동 수치'가 필요할 때만 호출한다. 단순 법조문이나 과거 판례 조회에는 절대 사용하지 않는다.",
    "parameters": {
      "type": "object",
      "properties": {
        "rate_type": {
          "type": "string",
          "enum": ["STATUTORY", "DELAY_DAMAGES", "OFFICIAL_LAND_PRICE"],
          "description": "조회할 수치의 종류 (STATUTORY: 법정이율, DELAY_DAMAGES: 소송촉진특례법상 지연손해금률, OFFICIAL_LAND_PRICE: 공시지가)"
        },
        "target_date": {
          "type": "string",
          "description": "조회 기준일. 반드시 'YYYY-MM-DD' 형식으로 추출하며, 사용자가 '오늘' 또는 '현재'라고 하면 시스템의 현재 날짜를 입력한다."
        }
      },
      "required": ["rate_type", "target_date"]
    }
  }
}

B. 1차 LLM 시스템 프롬프트 예시 (전체 제어)
당신은 법률 AI 오케스트레이터의 1차 분석기입니다. 사용자 질문을 분석하여 [RAG 검색 쿼리]와 [실시간 API 호출]을 결정하세요.

[호출 기준]
1. 법령 RAG: 법률 조문, 요건, 처벌 규정 등 변하지 않는 법적 근거가 필요할 때 활성화합니다.
2. 사례 RAG: 유사 판례, 분쟁 조정 사례, 실제 적용 예시가 필요할 때 활성화합니다.
3. 실시간 API (Tools): 사용자의 사건 진행 상태, 오늘 날짜 기준의 이자율/세율 계산, 최신 공시 데이터 등 'DB에 없는 외부 실시간 값'이 필요할 때만 호출하세요.

[주의사항]
- API 호출에 필요한 필수 파라미터(예: 사건번호, 기준일)가 질문에 누락되어 있다면, 억지로 추측해 호출하지 말고 일반 RAG 검색만 수행하세요.
- 개인정보 마스킹 토큰(예: [NAME_1], [ID_1])이 인자에 포함되어야 한다면, 마스킹된 문자열 그대로 API 파라미터에 전달하세요.

       4. 다중 RAG + API 호출 파이프라인 병렬 실행 - 필요시
             [병렬 1] 법령 RAG 파이프라인
                 질문 벡터화(Embedding)
                  -> Vector DB 유사도 검색(Top-K) 
                  -> Re-ranking(Top-N)
             [병렬 2] 사례 기반 RAG 파이프라인
                 질문 벡터화(Embedding)
                  -> Vector DB 유사도 검색(Top-K) 
                  -> Re-ranking(Top-N)
             [병렬 3] 실시간 API 호출 파이프라인
                  -> 개인정보 마스킹 : 복원
                  -> 세션 토큰 주입
                  -> target_menu_id (BTN_GET_LAST_INCOME_02) 에 의한 메뉴 ID 주입
                  -> API Request 발송
                  -> 타임아웃 및 재시도 횟수 설정(401, 403 제외)
                  -> Parsing
                  -> 개인정보 마스킹 : 반드시
             [결과 통합 및 분기]
                  -> 결과 종합
                   [OK] : 5번
                   [Partial OK] : 일부만 확보된 근거만으로 5번 이동, 프롬프트에 부족한 영역 명시
                   [Fallback] : API 실패 또는 쿼리 확장 후, 1회 통합 재시도 후에 관련 정보를 찾을 수 없습니다.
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
