---
layout: post
title: 백엔드 서비스 분석과 설계 (4)
lang: ko
translation_key: backend-design-4
---

3.5편 마지막에 숙제를 하나 냈다. ShowtimeCreator에서 티켓을 생성하는 부분을 떼어 내서 TicketCreator를 만들면 테스트 코드는 얼마나 고쳐야 할까?

그런데 생각해 보니 우리는 아직 테스트 코드를 한 줄도 작성하지 않았다. 어디에 무슨 테스트를 작성했는지 알아야 고칠 게 있는지도 알 수 있을 것이다.

이번에는 지난 시간까지 설계한 `상영시간 생성하기`를 구현해 보면서 테스트 코드를 작성해 보자.

## 1. 무엇부터 구현해야 할까?

3편의 시퀀스 다이어그램을 보면 서비스들이 어떤 순서로 호출되는지 알 수 있다. 이번에는 각 서비스가 어떤 서비스에 의존하는지 한눈에 볼 수 있도록 컴포넌트 다이어그램을 그려 보자. 상영시간과 티켓을 생성하는 부분만 남기고, 이름은 3.5편에서처럼 줄여 썼다.

{% plantuml style="max-width: 100%" aria-label="Controller에서 Worker를 거쳐 상영시간과 티켓을 저장하는 서비스까지의 의존 관계" %}
@startuml
skinparam componentStyle rectangle
skinparam shadowing false
component "ShowtimeCreationController" as Controller
component "ShowtimeCreationService" as Service
component Worker
component Validator
component ShowtimeCreator
component ShowtimesService
component TicketsService
database ShowtimesDB
database TicketsDB

Controller --> Service
Service --> Worker
Worker --> Validator
Worker --> ShowtimeCreator
Validator --> ShowtimesService : 조회
ShowtimeCreator --> ShowtimesService : 상영시간 생성
ShowtimeCreator --> TicketsService : 티켓 생성
ShowtimesService --> ShowtimesDB
TicketsService --> TicketsDB
@enduml
{% endplantuml %}

이 중에서 제일 먼저 구현할 것은 무엇일까?

### 1.1. DB부터 시작해서 위로 올라간다

많은 개발자들이 DB 테이블부터 만드는 상향식(bottom-up) 개발에 익숙할 것이다. 일단 `showtimes` 테이블을 만들고 나면 뭔가 일이 좀 진행된 것 같은 기분이 든다.

테이블을 만들었으니 데이터를 넣어 보자. `ShowtimesService`에 상영시간을 저장하는 함수를 작성한다. 잘 동작하는지 어떻게 확인할까?

```ts
async function main() {
    // DB에 접속하고 서비스를 초기화하는 코드는 생략했다.
    const showtimes = await showtimesService.createShowtimes(
        [createShowtimeDto], transactionId
    )
    console.log(showtimes)
}
```

실행해 보니 상영시간이 잘 생성된다. 이번에는 `TicketsService`에 티켓을 생성하는 함수를 작성한다. 마침 위에서 생성한 상영시간이 있으니 그걸 이용하면 되겠다.

```ts
const tickets = await ticketsService.createTickets(
    buildTicketDtos(showtimes[0], theater.seatmap), transactionId
)
console.log(tickets)
```

한 단계 더 올라가서 두 서비스를 호출하는 ShowtimeCreator까지 구현했다고 하자. `main()`에 작성했던 코드를 지우고 이번에는 이렇게 실행해 본다.

```ts
const result = await showtimeCreator.create(createDto, transactionId)
console.log(result)
// { createdShowtimeCount: 1, createdTicketCount: 3 }
```

편의상 좌석이 A열 1번, 2번, 3번밖에 없는 극장에 오전 10시 상영을 한 번 등록했다. 상영시간 한 개에 티켓 세 장. 잘된다.

그런데 기껏 작성한 코드를 매번 지우려니 아깝다. 어차피 나중에 테스트 코드도 작성해야 하지 않나? `console.log()`를 `expect()`로 바꿔서 Jest로 실행하면 되겠다.

```ts
it('상영시간을 등록하면 좌석마다 티켓이 한 장씩 생성된다', async () => {
    const result = await showtimeCreator.create(createDto, transactionId)

    expect(result.createdShowtimeCount).toBe(1)
    expect(result.createdTicketCount).toBe(3)
})
```

`ShowtimesService`와 `TicketsService`를 구현할 때 작성했던 코드도 같은 방법으로 테스트 코드로 만들 수 있다. 함수를 하나 구현할 때마다 테스트가 하나씩 생기니 빠뜨리는 것도 없고, 나중에 테스트가 실패하면 어디를 고쳐야 할지 찾기도 쉬울 것 같다.

### 1.2. 리팩토링을 해 보자

이제 3.5편에서 했던 리팩토링을 해 보자. Worker의 코드가 다음과 같이 바뀐다.

```ts
// 리팩토링 전
await showtimeCreator.create(createDto, transactionId)

// 리팩토링 후
const showtimes = await showtimeCreator.bulkCreateShowtimes(createDto, transactionId)
await ticketCreator.bulkCreateTickets(showtimes, transactionId)
```

방금 작성한 테스트는 실행조차 할 수 없다. `showtimeCreator.create()`가 없어졌기 때문이다.

그러면 테스트 코드도 Worker처럼 두 함수를 호출하도록 고치면 되지 않을까?

그렇게 고쳐 놓고 이번에는 실수로 Worker에서 `ticketCreator.bulkCreateTickets()` 한 줄을 지웠다고 해 보자. 테스트는 성공한다. 테스트 코드에서 친절하게 티켓을 생성해 주고 있으니까 말이다. 정작 관리자가 상영시간을 등록하면 티켓이 한 장도 생성되지 않는다.

테스트의 제목을 다시 읽어 보자.

> 상영시간을 등록하면 좌석마다 티켓이 한 장씩 생성된다.

제목은 마음에 든다. 그러면 테스트도 관리자가 하는 것처럼 상영시간을 등록하는 데서 시작해 보면 어떨까?

## 2. REST API부터 시작해서 아래로 내려간다

이번에는 다이어그램 맨 위에서 개발을 시작해 보자. 제일 먼저 호출할 API는 무엇일까?

[2편]({% post_url ko/2025-05-01-backend-design-2 %})에서 관리자가 상영시간을 등록하는 과정을 프론트엔드와 백엔드로 나눠서 시퀀스 다이어그램을 그렸다. 그때 정한 REST API에 3편의 설계를 반영하면 다음과 같다.

{% plantuml style="max-width: 100%" aria-label="영화와 극장, 기존 상영시간을 조회한 후 상영시간 생성을 요청한다." %}
@startuml
hide footbox
participant Frontend
participant Backend

Frontend -> Backend: 영화 목록 요청\nGET /showtime-creation/movies
Frontend <-- Backend: movies[]
Frontend -> Backend: 극장 목록 요청\nGET /showtime-creation/theaters
Frontend <-- Backend: theaters[]
Frontend -> Backend: 기존 상영시간 조회\nPOST /showtime-creation/showtimes/search
Frontend <-- Backend: showtimes[]
Frontend -> Backend: 상영시간 생성 요청\nPOST /showtime-creation/showtimes
Frontend <-- Backend: 202 Accepted, { transactionId }
@enduml
{% endplantuml %}

관리자가 상영시간 생성 페이지에 들어가면 영화 목록부터 보여 줘야 한다. DB 테이블을 하나도 만들지 않았는데 벌써 실행해 보고 싶은 코드가 있다.

```sh
curl http://localhost:3000/showtime-creation/movies
```

실행하면? 당연히 안 된다. 아직 구현을 안 했으니까.

그런데 구현이 끝나면 어떤 결과가 나와야 할지는 알고 있다. 등록된 영화가 한 편도 없다면 빈 배열이, 한 편을 등록했다면 그 영화가 목록에 나와야 한다. 그러면 이왕 작성한 `curl` 명령에 기대하는 결과까지 적어 보자.

### 2.1. 스텁부터 만든다

나는 프로젝트를 진행할 때 주니어 개발자에게도 먼저 `curl`로 API를 호출하는 셸 스크립트를 작성하게 한다. 예를 들면 아래와 같다. `TEST`는 `curl`을 감싼 함수로 HTTP 상태 코드를 확인하고 응답 본문을 `BODY`에 담아 준다.

```sh
set -e

# 등록된 영화가 없는 상태에서 시작한다.
TEST "영화 목록을 조회한다" 200 GET /showtime-creation/movies
echo "$BODY" | jq -e '. == []'
```

마지막 줄은 응답이 빈 배열인지 확인하는 코드다.

이제 이 테스트를 성공시키려면 어디까지 구현해야 할까?

```ts
@Controller('showtime-creation')
class ShowtimeCreationController {
    @Get('movies')
    searchMovies() {
        return []
    }
}
```

이게 전부다. 아직 영화 목록을 조회하는 기능이 없으니까 일단 정해 놓은 값을 돌려준다. 이렇게 실제 구현을 대신해서 미리 준비한 값을 반환하는 코드를 스텁(stub)이라고 한다.

{% plantuml style="max-width: 100%" aria-label="같은 영화 목록 요청에 처음에는 Controller가 빈 배열을, 구현 후에는 MoviesService에서 조회한 목록을 반환한다." %}
@startuml
hide footbox
participant "셸 스크립트" as Script
participant Controller
participant "ShowtimeCreation\nService" as Creation
participant MoviesService as Movies

group 스텁
    Script -> Controller: 영화 목록 요청
    Controller --> Script: []
end

group 구현을 마치면
    Script -> Controller: 영화 목록 요청
    Controller -> Creation: searchMovies()
    Creation -> Movies: searchMovies()
    Movies --> Creation: movies[]
    Creation --> Controller: movies[]
    Controller --> Script: movies[]
end
@enduml
{% endplantuml %}

이렇게 해 놓으면 프론트엔드 개발자도 스크립트를 실행해 볼 수 있다. 서버에 접속은 되는지, 요청 경로가 맞는지 확인하고, 영화가 한 편도 없을 때의 화면도 구현할 수 있다.

물론 이대로라면 영화를 아무리 많이 등록해도 프론트엔드 개발자는 평생 빈 목록만 보게 될 것이다.

### 2.2. 테스트를 하나 더 작성한다

앞의 스크립트에 이어서 영화를 한 편 등록하고 다시 목록을 조회해 보자. 영화 제목과 러닝타임 등은 `movie.json`에 넣어 뒀다.

```sh
TEST "영화를 한 편 등록한다" 201 POST /movies \
  -H 'Content-Type: application/json' \
  -d @movie.json

MOVIE_ID=$(echo "$BODY" | jq -er '.id')

TEST "상영시간을 등록할 영화를 조회한다" 200 GET /showtime-creation/movies
echo "$BODY" | jq -e --arg id "$MOVIE_ID" 'map(.id) == [$id]'
```

영화를 등록하는 API가 이미 구현되어 있다고 해도 마지막 줄에서 실패한다. 방금 등록한 영화의 ID가 나와야 하는데 우리가 작성한 스텁은 무조건 빈 배열을 반환하기 때문이다.

이제 Controller가 `ShowtimeCreationService`를 호출하고 `ShowtimeCreationService`가 다시 `MoviesService`를 호출하도록 한 단계씩 구현해 내려간다. 방금 등록한 영화가 조회되면 두 번째 테스트도 성공한다. 처음 작성한 빈 목록 테스트도 계속 성공해야 한다.

이렇게 위에서부터 아래로 내려가는 하향식(top-down) 개발을 하면 편리한 점이 있다. Controller를 작성할 때나 DB에서 영화를 조회하는 코드를 작성할 때나 똑같은 스크립트를 실행하면 된다. 앞에서처럼 함수를 하나 작성할 때마다 `main()`을 고칠 필요가 없다.

그런데 우리가 지금 뭘 한 걸까?

테스트를 먼저 작성하고 실패하는 것을 확인한 다음, 그 테스트가 성공하도록 구현했다. 이게 TDD다.

### 2.3. 셸 스크립트는 어디까지 작성할까?

나는 셸 스크립트에 주로 유스케이스의 기본 흐름을 작성한다. 위의 예라면 영화 목록 조회에 이어서 극장과 기존 상영시간을 조회하고 상영시간 생성을 요청하는 데까지 작성한다. 프론트엔드 개발자가 어떤 API를 어떤 순서로 호출해야 하는지 물어보면 이 스크립트를 건네주면 된다. 직접 실행해 볼 수도 있으니 꽤 쓸 만한 API 문서다.

이 스크립트는 E2E 테스트에도 쓸 수 있다. 예를 들어 GitHub Actions에서 테스트용 백엔드와 DB를 띄우고 같은 스크립트를 실행하면 된다.

```yaml
- name: 테스트 환경 실행
  run: docker compose up --build --wait

- name: 상영시간 생성 시나리오 실행
  run: bash tests/showtime-creation.sh
```

그러면 상영시간이 겹치는 경우도 이 셸 스크립트에 작성하면 될까? 겹치는 상영시간이 하나면? 여러 개면? 극장이 여러 곳이면?

벌써부터 셸 스크립트를 작성하기 싫어진다. 이런 테스트는 Jest 같은 테스트 프레임워크를 사용하는 게 훨씬 편하다.

## 3. 무엇을 테스트해야 할까?

### 3.1. 좌석마다 티켓이 한 장씩 생성되는가?

이제 처음에 작성했던 테스트로 돌아가 보자.

> 상영시간을 등록하면 좌석마다 티켓이 한 장씩 생성된다.

테스트 제목을 읽다 보니 한 가지 더 마음에 걸린다. 아까는 티켓이 세 장 생성됐으니까 테스트가 성공했다. 그런데 세 장이 전부 A열 1번 티켓이면?

[1편]({% post_url ko/2025-04-01-backend-design-1 %})에서 도메인 전문가가 좌석이 중복 예약되는 바람에 고객센터에서 고생을 많이 했다고 했다. 그분이 이 테스트를 보면 뭐라고 할까?

이번에는 테스트 제목에 적힌 대로 해 보자. 관리자가 사용하는 API로 상영시간을 등록한 뒤, 그 상영시간에 어떤 좌석의 티켓이 생겼는지 조회한다.

```ts
it('상영시간을 등록하면 좌석마다 티켓이 한 장씩 생성된다', async () => {
    const movie = await registerMovie()
    const theater = await registerTheater(['A1', 'A2', 'A3'])

    await registerShowtime(movie, theater, '10:00')

    const seats = await getTicketSeats(theater, '10:00')
    expect(seats.sort()).toEqual(['A1', 'A2', 'A3'])
})
```

예제에서 `registerShowtime()`은 상영시간 등록을 요청하고 등록이 끝날 때까지 기다리는 테스트용 함수다.

이 테스트를 작성해 놓고 TicketCreator를 분리하면 테스트 코드에서 어디를 고쳐야 할까?

고칠 곳이 없다. 테스트 코드에서는 애초에 ShowtimeCreator를 호출한 적이 없다. 반면 Worker에서 티켓 생성 코드를 한 줄 빼먹으면 이번에는 테스트가 실패한다. A열 1번 티켓만 세 장 만들어도 마찬가지다.

물론 DB 테이블부터 만들었어도 이렇게 테스트를 작성할 수 있다. 거꾸로 REST API부터 구현하면서도 함수마다 테스트를 작성할 수 있다.

내가 하향식 개발을 선호하는 이유는 **개발하면서 계속 실행해 보는 코드가 그대로 내가 남기고 싶은 테스트 코드가 되기 때문이다.**

### 3.2. 유닛 테스트는 언제 작성할까?

유닛 테스트의 유닛(unit)을 함수라고 생각하면 함수를 하나 작성할 때마다 테스트도 하나씩 작성해야 할 것 같다. 나는 이때 유닛을 하나의 동작(behavior)으로 해석한다. 동작을 하나 정해 놓고 그 동작을 어디에서 테스트하면 가장 편할지 생각해 본다.

예를 들어 기존 상영시간과 겹치면 등록이 안 돼야 한다. [2편의 유스케이스 명세서]({% post_url ko/2025-05-01-backend-design-2 %})를 보니 어떤 상영시간과 겹치는지도 관리자에게 알려 줘야 한다. 그러면 오전 10시부터 12시까지 영화가 상영되는 극장에 10시 30분 상영을 등록해 보고, 10시 상영과 겹친다는 정보가 돌아오는지 확인하면 된다.

그런데 3편에서 설계한 `findConflictingShowtimes()`를 구현하다 보니 확인하고 싶은 게 자꾸 늘어난다.

- 10시 상영이 끝나는 12시에 다음 영화를 시작하면?
- 오전 9시에 시작해서 오후 1시에 끝나는 영화를 등록하면?
- 같은 시간에 옆 극장에서 상영하면?

이걸 확인할 때마다 영화를 등록하고 극장을 만들고 상영시간을 등록하고 작업이 끝날 때까지 기다려야 할까? 나라면 기존 상영시간과 등록할 상영시간을 함수에 직접 넘겨서 검사하겠다. 이런 경우에는 함수 하나를 테스트하는 게 훨씬 경제적이다.

반면 Validator가 이 함수를 호출해서 충돌하는 상영시간을 Worker에게 돌려주는 것까지 별도로 테스트할 필요가 있을까? 위에서 10시 30분 상영을 등록해 봤으니 나는 생략하겠다.

### 3.3. Jest가 마검이 될 때

Jest를 사용하다 보면 유용해 보이는 기능이 너무 많다. 테스트 관련 서적이나 글에서 소개하는 기법까지 이것저것 적용하다 보면 어느새 테스트 코드가 본문 코드보다 복잡해진다. 성검으로 태어난 Jest를 우리가 마검으로 만드는 것이다.

특히 `mock`의 유혹을 뿌리치기 어렵다. Worker를 테스트하기 위해 ShowtimeCreator를 mock했다고 해 보자.

```ts
expect(showtimeCreator.create).toHaveBeenCalledWith(createDto, transactionId)
```

아까 그 리팩토링을 하면 이 테스트도 고쳐야 한다. 기껏 호출할 함수를 두 개로 나눴더니 테스트 코드에도 똑같이 두 개를 적어 줘야 한다. 정작 A열 1번 티켓이 세 장 생기는 문제는 여전히 알 수 없다.

그렇다면 언제 mock을 사용할까? 나는 외부 라이브러리나 다른 팀에서 만든 모듈을 원하는 대로 동작시키기 어려울 때 주로 사용한다. 가령 Redis에 접속하지 못했을 때 헬스 체크 결과를 확인하려면 `redis.ping()`이 실패하도록 mock한다. 매번 Redis를 종료하고 싶지는 않으니까.

프론트엔드에서도 마찬가지다. 영화가 한 편도 없을 때의 화면을 확인하려고 DB에서 영화를 다 지울 수는 없지 않나? 뷰와 모델을 분리해 놓으면 모델이 빈 목록을 반환하도록 해서 그때의 화면을 확인할 수 있다. 자주 확인해야 하는 화면이라면 그 상태의 스냅샷을 남겨 두는 것도 방법이다.

## 4. 결론

1편에서 아무런 준비 없이 의미 있는 테스트를 먼저 작성하는 것은 쉽지 않다고 했다. 그래서 테스트에 관한 얘기를 하려고 유스케이스 다이어그램부터 그리기 시작했다. 어쩌다 보니 중간에 3.5편까지 쓰게 됐다.

그러면 규모가 작은 프로젝트에서도 TDD를 하려면 이 많은 다이어그램을 다 그려야 할까?

옆에 앉은 기획자에게 “10시부터 12시까지 영화가 상영되는데 10시 30분 상영을 또 등록하면 어떻게 할까요?”라고 물어봤다고 하자.

“등록이 안 되게 해 주세요.”

“그냥 등록에 실패했다고만 알려 주면 될까요?”

“아뇨. 어떤 상영시간하고 겹쳤는지 알려 줘야죠. 그래야 시간을 바꿔서 다시 등록할 수 있잖아요.”

여기까지 얘기를 나눴으면 테스트 이름부터 적어 보자.

```ts
it.todo('상영시간이 겹치면 등록에 실패한다')
it.todo('어떤 상영시간과 겹쳤는지 알려 준다')
```

2편에서 유스케이스 명세서의 대안 흐름에 적어 놓은 내용이다. 그때 테스트 이름도 거의 다 지어 놓은 셈이다.

> 소프트웨어 개발은 분석/설계/구현/검증이 물 흐르듯이 자연스럽게 흘러가야 한다.

---

이전 글: [백엔드 서비스 분석과 설계 (3.5)]({% post_url ko/2025-06-11-backend-design-3.5 %})
