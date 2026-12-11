---
layout: post
title: Backend Service Analysis and Design (3.5)
lang: en
translation_key: backend-design-3.5
---

I was going to go straight from Part 3 to testing. But the question I left you with kept nagging at me, so I've slipped in a Part 3.5.

## 1. One Thing Still Bothers Me

In the previous article, `ShowtimeCreationService` was doing too much, so we moved some of its responsibilities into three classes.

1. `ShowtimeCreationWorkerService` takes jobs off the queue and processes them one at a time.
2. `ShowtimeBulkValidatorService` checks that the movie and theaters exist and that the proposed showtimes don't overlap with existing ones.
3. `ShowtimeBulkCreatorService` creates the showtimes and generates the tickets.

Those names are a mouthful. I'll call them Worker, Validator, and ShowtimeCreator for short. Let's pick up the sequence diagram from Part 3 just after the request passes validation.

{% plantuml style="max-width: 100%" aria-label="ShowtimeCreator creates the showtimes and then generates the tickets." %}
@startuml
hide footbox
participant Worker
participant ShowtimeCreator

Worker -> ShowtimeCreator: create()
activate ShowtimeCreator
    ShowtimeCreator -> ShowtimeCreator: bulkCreateShowtimes()
    ShowtimeCreator -> ShowtimeCreator: bulkCreateTickets()
Worker <-- ShowtimeCreator: Showtime and ticket counts
deactivate ShowtimeCreator
@enduml
{% endplantuml %}

After all that refactoring, ShowtimeCreator still has two jobs. **Why does a service that creates showtimes also generate tickets?** Have we violated the single responsibility principle at the service level?

Let's go back to our original use case diagram.

{% plantuml style="max-width: 100%" aria-label="When an administrator creates a showtime, the system generates the tickets." %}
@startuml
left to right direction
actor "Administrator" as administrator
package "Movie Booking System" {
    usecase "Create showtimes" as CreateShowtimes
    usecase "Generate tickets" as GenerateTickets
}
administrator --> CreateShowtimes
CreateShowtimes ..> GenerateTickets
@enduml
{% endplantuml %}

There's no line connecting the administrator to `Generate tickets`. The administrator selects a movie and a theater, then adds a showtime. What do they have to do next?

Suppose they've just scheduled a 10 a.m. screening in a 500-seat theater. We certainly don't expect them to pull up the seat map and generate 500 tickets by hand, starting with seat A1. But can we tell them we've successfully added the showtime if we haven't generated a single ticket? Nobody can book a seat for the 10 a.m. screening.

That's why we wrote these two postconditions for the `Create Showtimes` use case in [Part 2]({% post_url en/2025-05-01-backend-design-2-en %}).

> - The movie's showtimes must be successfully registered.
> - Tickets for those showtimes must be generated.

As developers, we think of creating showtimes and generating tickets as two separate tasks. The administrator has one thing to do, which is to schedule a screening. When I design the system, my first priority is to preserve what scheduling a screening means to the administrator. That's what I mean by [Essence-Based Interpretation (EBI)]({% post_url en/2024-05-04-ebi-en %}).

## 2. Let's Split Them Up Anyway

If your instincts as a developer are still telling you to refactor, let's give it a try. We'll move the ticket generation code out of ShowtimeCreator and into `TicketBulkCreatorService`, or TicketCreator for short.

{% plantuml style="max-width: 100%" aria-label="Worker passes the showtimes returned by ShowtimeCreator to TicketCreator to generate the tickets." %}
@startuml
hide footbox
participant Worker
participant ShowtimeCreator
participant TicketCreator

Worker -> ShowtimeCreator: bulkCreateShowtimes()
Worker <-- ShowtimeCreator: showtimes
Worker -> TicketCreator: bulkCreateTickets(showtimes)
Worker <-- TicketCreator: Ticket count
@enduml
{% endplantuml %}

From the perspective of the single responsibility principle, I like this version better. Suppose the theater changes the format of its seat map. We'll have to change the code that reads each seat and generates a ticket. The code that creates showtimes stays the same. We can now handle the new seat map format without touching ShowtimeCreator.

So what happened to Essence-Based Interpretation?

Originally, ShowtimeCreator called two functions in succession. Now Worker calls two services in succession. Either way, Worker can tell the administrator the job is done only after all the tickets have been generated. We've divided the responsibilities between services, and the administrator still schedules the screening in a single step.

## 3. While We're at It

TicketCreator calls `TheatersService` to fetch the theater's seat map. If `TheatersService` stops responding, TicketCreator has to wait. So does Worker, which called TicketCreator.

In a microservices architecture, teams sometimes use a message broker to keep failures like this from spreading. Since we've already split the two services, let's try having them communicate asynchronously. ShowtimeCreator publishes an event once it has created the showtimes. TicketCreator receives the event and generates the tickets.

{% plantuml style="max-width: 100%" aria-label="When ShowtimeCreator publishes the event, Worker still has no word on whether ticket generation succeeded." %}
@startuml
hide footbox
participant Worker
participant ShowtimeCreator
queue "Message broker" as Broker
participant TicketCreator

Worker -> ShowtimeCreator: Create showtimes
ShowtimeCreator ->> Broker: Showtimes created
Worker <-- ShowtimeCreator: showtimes
note over Worker
    Can we tell the admin
    the job is done?
end note
Broker ->> TicketCreator: Showtimes created
TicketCreator -> TicketCreator: Generate tickets
@enduml
{% endplantuml %}

Worker can now move on to the next request without waiting for TicketCreator. When does the administrator who scheduled the 10 a.m. screening get a confirmation?

Somebody has to remember that we're still generating tickets for that screening. When TicketCreator finishes, we have to match the result to the original request and notify the right administrator. Previously, Worker had the result as soon as `bulkCreateTickets()` returned.

But didn't we go to the trouble of introducing a queue in Part 3 precisely so we could process requests asynchronously?

We worked out that scheduling two months of screenings across 4,000 theaters nationwide would require us to generate 960 million tickets. We could hardly ask the administrator to sit there waiting for a response in the browser. We decided to acknowledge the request right away and notify them when the job was done.

The first queue cut down the time the administrator spent waiting. This one cuts down the time Worker spends waiting. Is that worth all the extra code we just discussed?

Suppose we had to keep scheduling screenings at other theaters even when we couldn't retrieve one theater's seat map. Then it would be worth looking at how to divide the work by theater. So far, we have no such requirement. I'd stop at having Worker call the two services synchronously.

## 4. How Much Design Is Enough?

Given enough time, I'd split off TicketCreator. In my experience, though, there's rarely enough time. If we had to start implementing ticket purchases right away, I'd be quite happy to go ahead with the design from Part 3.

The same goes for the time we spend on design. We've been assuming a one-person project all along. Did we really need to draw a loop in a sequence diagram to show how to generate a ticket for every seat? If I were implementing this on my own, I'd probably have put down my pen long before I got that far.

Now suppose you ask the designer and the developer, “When I add a showtime, does the system generate the tickets too?” What if they give you different answers? Suddenly, that one line we wrote under postconditions in Part 2 comes in handy.

Now we really are going to talk about testing. Suppose we implement the design from Part 3, write our tests, and then split off TicketCreator. How much of the test code will we have to change?

---

Previous: [Backend Service Analysis and Design (3)]({% post_url en/2025-06-01-backend-design-3-en %})

Next: [Backend Service Analysis and Design (4)]({% post_url en/2025-06-18-backend-design-4-en %})
