 # Excluded Keywords 정리

  ## 개요

  `excluded-keywords`는 **로컬 우선(local-first)** 구조로 관리한다.

  앱은 실행 중 기준 상태를 로컬 `DataStore`에 두고, 사용자가 로그인한 경우에만 서버와 동기화한다.

  다만 중요한 전제가 하나 있다.

  로그인 상태에서 event 관련 API를 호출할 때 `Authorization` 토큰이 함께 전달되면, 서버가 사용자의 `excluded-keywords`를 **자동으로 적용한 결과**를 내려준다.
  즉:

  - 비로그인 상태: 앱이 로컬에서 excluded keywords를 적용한다
  - 로그인 상태: 서버가 excluded keywords를 적용한다
  - 로그인 상태: 클라이언트가 event를 다시 excluded keywords로 로컬 필터링하면 안 된다

  이 차이 때문에, `excluded-keywords`는 **로컬 저장**과 **서버 동기화**를 분리해서 생각해야 한다.

  ---

  ## 핵심 원칙

  - 실행 시점의 기준 상태(source of truth)는 로컬 `DataStore`이다.
  - 로그인 성공 시 서버의 excluded keywords를 `GET`해서 로컬을 덮어쓴다.
  - 비로그인 상태에서는 excluded keywords를 로컬에만 저장하고 사용한다.
  - 로그인 상태에서는 excluded keywords 변경 시 서버에도 반영한다.
  - 로그인 상태에서 event 제외 로직의 실제 주체는 서버다.
  - 로그인 상태에서는 excluded keywords 기준으로 정확한 미리보기 개수를 클라이언트가 계산할 수 없다.
  - 따라서 로그인 상태의 필터 시트 버튼은 `n개의 행사 보기`가 아니라 그냥 `행사 보기`를 사용한다.
  - 비로그인 상태에서는 로컬 필터가 가능하므로 `n개의 행사 보기`를 유지한다. (개인적으로는 로직을 수정하는게 나을거 같다?)

  ---

  ## 로컬 데이터 구조

  앱 내부에서는 excluded keywords를 로컬 DataStore에 저장한다.

  ### 로컬 저장용 모델

  StoredExcludedKeywordItem(
      id: Long?,
      keyword: String,
      createdAt: String?
  )

  ### 서버 응답용 모델

  ExcludedKeywordItemResponse(
      id: Long,
      keyword: String,
      createdAt: String
  )

  설명:

  - 비로그인 상태에서 생성한 항목은 서버 id가 없으므로 id = null일 수 있다
  - 비로그인 상태에서 생성한 항목은 createdAt = null일 수 있다
  - 로그인 후 서버와 동기화되면, 서버 기준 데이터로 로컬이 덮어써진다

  ———

  ## GET은 언제 호출하나

  ## 1. 로그인 성공 직후

  로그인에 성공하면 바로 다음 API를 호출한다.

  GET /api/v1/users/me/excluded-keywords

  그리고 응답으로 받은 items 전체를 로컬 DataStore에 통째로 덮어쓴다.

  목적:

  - 서버에 저장된 최신 excluded keywords를 앱에 가져온다
  - 각 keyword의 서버 id를 확보한다
  - 이후 DELETE를 가능하게 만든다

  ———

  ## 2. 로그인 상태에서 POST 성공 직후

  POST는 성공해도 새로 생성된 excluded keyword의 id를 응답으로 주지 않는다.

  그래서 로그인 상태에서 keyword를 추가하면:

  1. POST 성공
  2. 즉시 GET 재호출
  3. GET 결과로 로컬 덮어쓰기

  이 흐름으로 서버가 발급한 id를 회수한다.

  ———

  ## 3. 로그인 상태에서 DELETE 성공 직후

  DELETE도 성공 후 즉시 GET을 다시 호출한다.

  목적:

  - 서버 기준 최종 상태를 다시 받아오기 위함
  - 로컬 상태와 서버 상태의 차이를 없애기 위함

  ———

  ## POST는 언제 호출하나

  POST는 사용자가 excluded keyword를 추가할 때 사용한다.

  ### 비로그인 상태

  - 로컬 DataStore만 수정한다
  - 서버 호출은 하지 않는다

  즉:

  - keyword 추가
  - 로컬 저장 완료
  - 끝

  ———

  ### 로그인 상태

  로그인 상태에서 keyword를 추가하면 다음 순서로 동작한다.

  1. 로컬 DataStore에 optimistic update를 먼저 반영한다
  2. POST /api/v1/users/me/excluded-keywords 호출
  3. POST가 성공하면 즉시 GET /api/v1/users/me/excluded-keywords 호출
  4. GET 결과로 로컬 DataStore를 덮어쓴다
  5. POST가 실패하면 로컬을 이전 상태로 롤백한다
  6. POST는 성공했지만 뒤이은 GET이 실패해도 로컬을 이전 상태로 롤백한다

  즉 로그인 상태에서 add의 완료 조건은:

  - POST 성공
  - GET 재동기화 성공

  둘 다 만족해야 한다.

  ———

  ## 왜 POST 뒤에 GET을 하나

  이유는 간단하다.

  서버 POST 응답에는 새 keyword의 id가 없다.
  그런데 DELETE를 하려면 이 id가 필요하다.

  그래서 로그인 상태에서 추가한 뒤에는 반드시 GET을 다시 해서:

  - 서버가 부여한 id
  - 서버 기준 최종 상태

  를 회수해야 한다. (이것도 수정했으면...)

  ———

  ## DELETE는 언제 호출하나

  DELETE는 사용자가 excluded keyword를 제거할 때 사용한다.

  ### 비로그인 상태

  - 로컬 DataStore에서만 제거한다
  - 서버 호출은 하지 않는다

  ———

  ### 로그인 상태 + 서버 id가 있는 경우

  삭제 대상 항목에 id != null 이면 다음 순서로 동작한다.

  1. 로컬에서 optimistic delete를 먼저 반영한다
  2. DELETE /api/v1/users/me/excluded-keywords/{excludedKeywordId} 호출
  3. DELETE가 성공하면 즉시 GET /api/v1/users/me/excluded-keywords 호출
  4. GET 결과로 로컬 DataStore를 덮어쓴다
  5. DELETE가 실패하면 로컬을 이전 상태로 롤백한다
  6. DELETE는 성공했지만 뒤이은 GET이 실패해도 로컬을 이전 상태로 롤백한다

  ———

  ### 로그인 상태 + 서버 id가 없는 경우

  삭제 대상 항목에 id == null 이면 서버에 없는 로컬 전용 항목으로 간주한다.

  이 경우:

  - 로컬에서만 제거한다
  - 서버 DELETE는 호출하지 않는다

  이 상황은 보통 다음 경우에 생긴다.

  - 비로그인 상태에서 키워드를 추가했다
  - 아직 로그인 후 서버 GET으로 덮어쓰기 전이다

  ———

  ## 왜 DELETE 뒤에도 GET을 하나

  로그인 상태에서는 서버를 최종 기준 상태로 보기 때문이다.

  DELETE 성공 후 GET을 다시 하는 이유:

  - 서버 기준 최종 상태를 다시 받아오기 위함
  - 로컬 optimistic 상태와 실제 서버 상태를 일치시키기 위함
  - 이후 다시 삭제할 때 필요한 상태를 안정적으로 유지하기 위함

  ———

  ## 이벤트 필터링과의 관계

  이 부분이 가장 중요하면서도 골 때려서, 제가 직접 적었습니다. (문체 달라진 거 죄송)

  ## 비로그인 상태

  비로그인 상태에서는 앱이 excluded keywords를 직접 로컬 필터링하기 때문에 전혀 문제가 없음.

  즉:

  - excluded keywords가 실제 event 목록에 로컬로 반영된다
  - 미리보기 개수 계산이 가능하다
  - 필터 시트 버튼에 n개의 행사 보기를 표시할 수 있다

  그래서 여기는 별로 문제가 없는 상태입니다. 

  ———

  ## 로그인 상태

  로그인 상태에서는 event API 요청에 토큰이 실린다.
  그러면 서버가 사용자의 excluded keywords를 자동 적용한 결과를 내려준다. -> 만악의 근원

  즉:

  - 서버가 이미 excluded keywords를 반영한 결과를 보낸다
  - 서버는 제목뿐 아니라 본문/내용까지 보고 제외할 가능성이 있다
  - 클라이언트는 동일한 기준을 정확히 재현할 수 없다 
  - 따라서 클라이언트가 excluded keywords로 event를 다시 로컬 필터링하면 안 된다

  그래서 로그인 상태에서는:

  - excluded keywords를 event 로컬 필터에 다시 적용하지 않는다
  - event 제외 결과는 서버 재조회 결과로만 반영된다

  코멘트: 좀 더 정확하게는 물론 클라이언트에서 필터 로직을 재현할 수는 있는데, 다음과 같은 문제가 있습니다. 예를 들어서 이미 A, B가 적용 되어 있다고 해봅시다. 이 상태에서 서버에서 보내주는 이벤트는 이미 적용되어 있는 상태입니다.
이제 필터에서 A를 제거합니다. 이벤트는 늘어나겠죠? 문제가 되는 부분은 "nnn개 행사 보기" 입니다. 
만약 저 nnn개를 보여주려면, 키워드가 제거/추가될 때마다 매 번 서버에 
1. DELETE api로 excluded-keywords 제거
2. GET /month (혹은 /day)

를 매번 불러와야 합니다. 이는 몇 가지 문제가 있습니다.
- 서버와의 소통에 따른 불가피한 지연 시간과 랙: 실제 제가 구현해봤는데 단순히 필터 하나 추가하는데 너무 불편하고 사용성이 떨어졌습니다.
- 아직 "행사 보기"를 안 눌렀는데 내부적으로는 필터가 적용되어 있다고 판단하고 로직을 돌리는 것 자체가 부담스럽습니다.

추후 다음 분이 로그인 환경에서도 "nnn개 행사 보기"를 위해 1. DELETE api로 excluded-keywords 제거 2. GET /month (혹은 /day)를 하신다면, 이를 반드시 인지하고 충분한 사용성 평가 뒤 수정해주시길 바라는 상황입니다.

  ———

  ## 필터 시트 동작

  ### Draft 수정

  excluded keyword를 추가하거나 제거하면 우선 draft 상태만 바뀐다.

코멘트: 이것도 사용성 평가에 의한 것+필터 로직에 따른 철학입니다.

  ———

  ### Apply 버튼

  실제 필터 적용은 반드시 버튼을 눌렀을 때만 일어난다.

  - 비로그인 상태:
      - 로컬 미리보기 가능
      - 버튼 문구: n개의 행사 보기
  - 로그인 상태:
      - excluded keywords는 서버가 적용
      - 클라이언트가 정확한 개수를 알 수 없음
      - 버튼 문구: 행사 보기

  즉 로그인 상태에서는 이 버튼이 “정확한 개수 미리보기”가 아니라, “서버 기준 결과 다시 불러오기” 역할에 가깝다.

  ———

  ## 동시성 처리

  excluded keywords 관련 작업은 repository 내부에서 직렬화한다.

  즉:

  - GET
  - POST + GET
  - DELETE + GET

  이 동시에 겹치지 않도록 Mutex를 사용한다.

  목적:

  - 상태 꼬임 방지
  - 로컬 optimistic 상태와 서버 재동기화 흐름 안정화
  - 중복 mutation 충돌 방지

  ———

  ## 현재 동작 요약

  ## 비로그인 상태

  - keyword 추가: 로컬만 반영
  - keyword 삭제: 로컬만 반영
  - event filtering: 로컬 excluded keyword 필터 적용
  - 필터 버튼: n개의 행사 보기

  ———

  ## 로그인 상태

  - 로그인 성공 직후: GET 후 로컬 덮어쓰기
  - keyword 추가: 로컬 optimistic update -> POST -> GET -> 로컬 덮어쓰기
  - keyword 삭제(id 있음): 로컬 optimistic delete -> DELETE -> GET -> 로컬 덮어쓰기
  - keyword 삭제(id 없음): 로컬만 삭제
  - event filtering: excluded keywords는 서버가 적용, 클라이언트는 재적용하지 않음
  - 필터 버튼: 행사 보기

  ———

  ## 설계 이유

  이 구조를 택한 이유는 서버와 클라이언트의 역할이 다르기 때문이다.

  서버는:

  - 로그인 상태에서 토큰만 보고 자동으로 excluded keywords를 적용한다
  - 제목뿐 아니라 본문까지 포함한 제외 로직을 가질 수 있다
  - 따라서 로그인 상태에서 실제 event filtering의 기준점이 된다

  클라이언트는:

  - 비로그인 상태에서도 keyword 목록을 유지해야 한다
  - 앱 재시작 후에도 상태를 복원해야 한다
  - 로그인 시 서버 상태와 동기화해야 한다
  - 로그인 상태에서는 event를 이중 필터링하면 안 된다

  그래서 최종적으로 다음 모델을 사용한다.

  - 로컬 DataStore: 앱 실행 중 기준 상태
  - 서버 GET: 로그인 시 로컬 상태를 갱신하는 upstream
  - 비로그인: 로컬 필터링
  - 로그인: 서버 필터링

  ———

  ## 한 줄 정리

  excluded-keywords는 항목 목록 자체는 로컬에 저장하고,
  로그인 상태에서는 서버와 동기화하며,
  실제 event 제외는 비로그인일 때만 로컬에서, 로그인일 때는 서버에서 수행한다.