---
layout: post
title: 백엔드 서비스 분석과 설계 (3.5)
lang: ko
translation_key: backend-design-3.5
---

3편을 마치고 바로 테스트 얘기를 하려고 했는데, 마지막에 남겨 둔 질문이 마음에 걸려서 3.5편을 끼워 넣는다.

## 1. 그런데 말입니다

지난 시간에 `ShowtimeCreationService`가 하는 일이 너무 많아서 그중 일부를 세 개의 클래스로 옮겼다.

1. `ShowtimeCreationWorkerService`는 큐에 쌓인 작업을 하나씩 꺼내서 처리한다.
1. `ShowtimeBulkValidatorService`는 영화와 극장이 존재하는지, 기존 상영시간과 겹치지는 않는지 검사한다.
1. `ShowtimeBulkCreatorService`는 상영시간과 티켓을 생성한다.

이름이 길어서 각각 Worker, Validator, ShowtimeCreator라고 부르겠다. 3편의 시퀀스 다이어그램에서 Validator의 검사를 통과한 다음에 무슨 일이 일어나는지 보자.

{% plantuml style="max-width: 100%" aria-label="ShowtimeCreator가 상영시간과 티켓을 차례로 생성한다." %}
@startuml
hide footbox
participant Worker
participant ShowtimeCreator

Worker -> ShowtimeCreator: create()
activate ShowtimeCreator
    ShowtimeCreator -> ShowtimeCreator: bulkCreateShowtimes()
    ShowtimeCreator -> ShowtimeCreator: bulkCreateTickets()
Worker <-- ShowtimeCreator: 생성한 상영시간 수, 티켓 수
deactivate ShowtimeCreator
@enduml
{% endplantuml %}

기껏 리팩토링을 해 놓고 보니 여전히 ShowtimeCreator가 두 가지 일을 하고 있다. **상영시간을 생성하는 서비스가 왜 티켓까지 생성할까?** 서비스 레벨에서 단일 책임 원칙을 어긴 건 아닐까?

이럴 때는 처음에 그렸던 유스케이스 다이어그램을 다시 보자.

{% plantuml style="max-width: 100%" aria-label="관리자가 상영시간을 등록하면 시스템이 티켓을 생성한다." %}
@startuml
left to right direction
actor "관리자" as administrator
package "Movie Booking System" {
    usecase "상영시간 생성하기" as CreateShowtimes
    usecase "티켓 생성하기" as GenerateTickets
}
administrator --> CreateShowtimes
CreateShowtimes ..> GenerateTickets
@enduml
{% endplantuml %}

관리자와 `티켓 생성하기` 사이에는 선이 없다. 관리자는 영화와 극장을 선택하고 상영시간을 등록한다. 그러고 나서 뭘 해야 할까?

좌석이 500개인 극장에 오전 10시 상영을 등록했다고 해 보자. 관리자가 좌석도를 펼쳐 놓고 A열 1번부터 티켓을 500장 만들 필요는 없다. 그렇다고 해서 티켓이 한 장도 없는 상태에서 관리자에게 상영시간을 성공적으로 등록했다고 알려 줘도 될까? 고객은 오전 10시 영화를 예매할 수 없는데 말이다.

그래서 [2편]({% post_url ko/2025-05-01-backend-design-2 %})에서 `상영시간 생성하기`의 사후 조건을 다음과 같이 정했다.

> - 영화의 상영시간이 성공적으로 등록되어야 합니다.
> - 상영시간에 해당하는 티켓이 생성되어야 합니다.

개발자는 상영시간을 생성하는 일과 티켓을 생성하는 일을 구분해서 생각한다. 관리자에게는 이 둘이 상영시간을 한 번 등록하는 일이다. 나는 설계할 때 관리자가 생각하는 `상영시간 등록`의 의미를 그대로 반영하는 것을 우선한다. [본질 기반 해석(EBI)]({% post_url ko/2024-05-04-ebi %}) 얘기다.

## 2. 그래도 나눠 보자

그래도 개발자 본능을 거스를 수 없다면 리팩토링을 해 보자. ShowtimeCreator에서 티켓을 생성하는 부분을 떼어 내서 `TicketBulkCreatorService`(이하 TicketCreator)를 만든다.

{% plantuml style="max-width: 100%" aria-label="Worker가 ShowtimeCreator에서 받은 상영시간을 TicketCreator에 넘겨 티켓을 생성한다." %}
@startuml
hide footbox
participant Worker
participant ShowtimeCreator
participant TicketCreator

Worker -> ShowtimeCreator: bulkCreateShowtimes()
Worker <-- ShowtimeCreator: showtimes
Worker -> TicketCreator: bulkCreateTickets(showtimes)
Worker <-- TicketCreator: 생성한 티켓 수
@enduml
{% endplantuml %}

고쳐 놓고 보니 단일 책임 원칙 관점에서는 이게 더 나아 보인다. 가령 극장의 좌석도 형식이 바뀌면 좌석을 하나씩 읽어서 티켓을 만드는 코드도 바뀐다. 상영시간을 만드는 코드는 그대로다. 이제 좌석도 때문에 ShowtimeCreator를 고칠 일은 없다.

그러면 앞에서 얘기한 본질 기반 해석은 어떻게 된 걸까?

처음에는 ShowtimeCreator가 두 함수를 차례로 호출했다. 이번에는 Worker가 두 서비스를 차례로 호출한다. 어느 쪽이든 티켓까지 다 만들어야 Worker가 관리자에게 작업이 끝났다고 알려 줄 수 있다. 서비스의 책임을 나눠도 관리자는 여전히 상영시간만 한 번 등록하면 된다.

## 3. 기왕 나눈 김에

지금은 TicketCreator가 극장의 좌석도를 가져오기 위해 `TheatersService`를 호출한다. 만약 `TheatersService`가 응답하지 않으면 TicketCreator도, TicketCreator를 호출한 Worker도 기다리게 된다.

MSA에서는 이런 장애 전파를 줄이기 위해 메시지 브로커를 이용하기도 한다. 우리도 기왕 두 서비스를 분리했으니 비동기로 통신하게 해 보자. ShowtimeCreator가 상영시간을 생성하고 이벤트를 발행하면 TicketCreator가 이 이벤트를 받아서 티켓을 생성한다.

{% plantuml style="max-width: 100%" aria-label="상영시간 생성 이벤트가 발행된 시점에 Worker는 아직 티켓 생성 결과를 모른다." %}
@startuml
hide footbox
participant Worker
participant ShowtimeCreator
queue "메시지 브로커" as Broker
participant TicketCreator

Worker -> ShowtimeCreator: 상영시간 생성 요청
ShowtimeCreator ->> Broker: 상영시간 생성 완료
Worker <-- ShowtimeCreator: showtimes
note over Worker
    관리자에게 완료를
    알려 줘도 될까?
end note
Broker ->> TicketCreator: 상영시간 생성 완료
TicketCreator -> TicketCreator: 티켓 생성
@enduml
{% endplantuml %}

이제 Worker는 TicketCreator가 응답할 때까지 기다리지 않고 다음 요청을 처리할 수 있다. 그럼 오전 10시 상영을 등록한 관리자는 언제 완료 메시지를 받게 될까?

누군가는 오전 10시 상영의 티켓을 아직 만드는 중이라는 걸 기억하고 있어야 한다. TicketCreator가 작업을 마치면 어느 요청에 대한 결과인지 찾아서 해당 관리자에게 알려 줘야 한다. 아까는 Worker가 `bulkCreateTickets()`의 실행 결과를 받아서 처리하면 그만이었다.

그런데 3편에서는 작업을 비동기로 처리하겠다고 애써 큐까지 도입하지 않았나?

3편에서 계산해 보니 전국 4,000개 극장에 두 달 치 상영시간을 한꺼번에 등록하면 티켓을 9억 6천만 장이나 만들어야 했다. 그동안 관리자가 브라우저에서 응답을 기다리게 할 수는 없어서 일단 요청을 접수하고 작업이 끝나면 알려 주기로 했다.

그때는 관리자가 기다리는 시간을 줄였다. 이번에는 Worker가 기다리는 시간을 줄인다. 이걸 위해서 방금 얘기한 코드를 추가로 작성할 만한 가치가 있을까?

가령 한 극장의 좌석도를 가져오지 못하는 동안에도 다른 극장의 상영시간을 계속 등록해야 한다면, 작업을 극장별로 나눠서 처리할 방법을 고민해 볼 만하다. 아직 우리에게 그런 요구사항은 없다. 나라면 두 서비스를 동기식으로 호출하는 선에서 멈추겠다.

## 4. 설계는 어디까지 해야 할까?

시간이 충분하다면 나는 TicketCreator를 분리하겠다. 그런데 지금까지의 경험으로는 시간이 충분했던 적이 별로 없다. 당장 티켓 구매 기능을 구현해야 한다면 3편에서 설계한 대로 개발을 시작해도 괜찮다고 생각한다.

설계에 들이는 시간도 마찬가지다. 지금까지 1인 개발을 가정하고 설계했는데, 좌석마다 티켓을 만드는 반복문까지 시퀀스 다이어그램으로 그릴 필요가 있었을까? 아마 내가 혼자 구현할 거라면 그리다가 말았을 것이다.

그런데 “상영시간을 등록하면 티켓도 만들어지는 건가요?”라는 질문에 설계자와 구현자의 대답이 다르다면 어떨까? 이때는 2편의 유스케이스 명세서에 적어 놓은 사후 조건 한 줄이 꽤 유용하다.

이제 정말로 테스트 얘기를 해 보자. 3편의 설계대로 구현하고 테스트 코드까지 작성한 다음에 TicketCreator를 분리하면, 테스트 코드는 얼마나 고쳐야 할까?

---

이전 글: [백엔드 서비스 분석과 설계 (3)]({% post_url ko/2025-06-01-backend-design-3 %})

다음 글: [백엔드 서비스 분석과 설계 (4)]({% post_url ko/2025-06-18-backend-design-4 %})
