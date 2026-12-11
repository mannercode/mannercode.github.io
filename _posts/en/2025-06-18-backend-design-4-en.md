---
layout: post
title: Backend Service Analysis and Design (4)
lang: en
translation_key: backend-design-4
---

I left you with a little homework at the end of Part 3.5. If we move ticket generation out of ShowtimeCreator and into a new TicketCreator, how much of our test code will we have to change?

Come to think of it, we haven't written a single line of test code yet. To answer that question, we'll need to know what we tested and where we put those tests.

Let's implement the `Create Showtimes` use case we've spent the last few articles designing and write the tests as we go.

## 1. What Should We Implement First?

The sequence diagrams in Part 3 show the order in which the services call one another. Let's draw a component diagram so we can see at a glance which services depend on which others. I've kept only the parts involved in creating showtimes and generating tickets, using the short names from Part 3.5.

{% plantuml style="max-width: 100%" aria-label="Dependencies from the controller through Worker to the services that store showtimes and tickets." %}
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
Validator --> ShowtimesService : Look up showtimes
ShowtimeCreator --> ShowtimesService : Create showtimes
ShowtimeCreator --> TicketsService : Generate tickets
ShowtimesService --> ShowtimesDB
TicketsService --> TicketsDB
@enduml
{% endplantuml %}

Where would you start?

### 1.1. Start with the Database and Work Up

Many developers are familiar with bottom-up development. You start by creating the database tables. Once the `showtimes` table exists, it feels like you've made some progress.

Now that we have a table, let's put some data in it. We write a function in `ShowtimesService` to save showtimes. How do we check that it works?

```ts
async function main() {
    // Database connection and service initialization omitted.
    const showtimes = await showtimesService.createShowtimes(
        [createShowtimeDto], transactionId
    )
    console.log(showtimes)
}
```

We run it and see that the showtime was created. Next we write a function in `TicketsService` to generate tickets. We can use the showtime we just created.

```ts
const tickets = await ticketsService.createTickets(
    buildTicketDtos(showtimes[0], theater.seatmap), transactionId
)
console.log(tickets)
```

Let's move up one level. Suppose we've finished implementing ShowtimeCreator, which calls both services. We delete the code we wrote in `main()` and try this instead.

```ts
const result = await showtimeCreator.create(createDto, transactionId)
console.log(result)
// { createdShowtimeCount: 1, createdTicketCount: 3 }
```

To keep things simple, we've scheduled a single 10 a.m. screening in a theater with just three seats, A1, A2, and A3. One showtime, three tickets. Looks good.

It seems a shame to keep throwing away perfectly good code. We'll have to write tests eventually, won't we? Let's replace `console.log()` with a couple of `expect()` calls and run the code with Jest.

```ts
it('generates one ticket per seat when a showtime is added', async () => {
    const result = await showtimeCreator.create(createDto, transactionId)

    expect(result.createdShowtimeCount).toBe(1)
    expect(result.createdTicketCount).toBe(3)
})
```

We can do the same with the code we wrote while implementing `ShowtimesService` and `TicketsService`. We end up with a test for every function we write. It's hard to miss anything, and if a test fails later, it should be easy to tell where to look.

### 1.2. Let's Refactor

Now let's make the change we discussed in Part 3.5. Here's how the code in Worker changes.

```ts
// Before refactoring
await showtimeCreator.create(createDto, transactionId)

// After refactoring
const showtimes = await showtimeCreator.bulkCreateShowtimes(createDto, transactionId)
await ticketCreator.bulkCreateTickets(showtimes, transactionId)
```

We can't even run the test we just wrote. The method it calls, `showtimeCreator.create()`, no longer exists.

Couldn't we just change the test to call both methods, the way Worker does?

Suppose we do that. Then, by mistake, we delete the line in Worker that calls `ticketCreator.bulkCreateTickets()`. The test passes. The test itself has kindly taken care of generating the tickets for us. Meanwhile, when an administrator adds a showtime, the system generates no tickets at all.

Let's read the name of that test again.

> generates one ticket per seat when a showtime is added

I like the name. What if we started the test by adding a showtime the same way an administrator would?

## 2. Start with the REST API and Work Down

This time we'll start at the top of the diagram. Which API do we call first?

In [Part 2]({% post_url en/2025-05-01-backend-design-2-en %}), we drew a sequence diagram showing what the frontend and backend do when an administrator adds showtimes. Here's the REST API we came up with, updated to reflect the design from Part 3.

{% plantuml style="max-width: 100%" aria-label="The frontend retrieves movies, theaters, and existing showtimes, then requests new showtimes." %}
@startuml
hide footbox
participant Frontend
participant Backend

Frontend -> Backend: List movies\nGET /showtime-creation/movies
Frontend <-- Backend: movies[]
Frontend -> Backend: List theaters\nGET /showtime-creation/theaters
Frontend <-- Backend: theaters[]
Frontend -> Backend: Find existing showtimes\nPOST /showtime-creation/showtimes/search
Frontend <-- Backend: showtimes[]
Frontend -> Backend: Request showtime creation\nPOST /showtime-creation/showtimes
Frontend <-- Backend: 202 Accepted, { transactionId }
@enduml
{% endplantuml %}

When the administrator opens the page for creating showtimes, the first thing we need to display is a list of movies. We haven't created a single database table yet, and I already have a command I'd like to run.

```sh
curl http://localhost:3000/showtime-creation/movies
```

What happens if we run it? It fails, of course. We haven't implemented anything yet.

But we already know what we want to get back. If we haven't registered any movies, we expect an empty array. If we've registered one movie, we expect to see it in the list. While we're writing that `curl` command, let's write down what we expect it to return.

### 2.1. Start with a Stub

On my projects, I ask even the most junior developers to start by writing a shell script that calls the API with `curl`. Here's an example. `TEST` is a wrapper around `curl` that checks the HTTP status code and saves the response body in `BODY`.

```sh
set -e

# Start with no movies in the system.
TEST "List movies" 200 GET /showtime-creation/movies
echo "$BODY" | jq -e '. == []'
```

The last line checks that the response is an empty array.

How much do we need to implement to make this test pass?

```ts
@Controller('showtime-creation')
class ShowtimeCreationController {
    @Get('movies')
    searchMovies() {
        return []
    }
}
```

That's it. We haven't written the code to look up movies yet, so for now we return a value we've chosen in advance. Code that stands in for the real implementation and returns a prepared response like this is called a stub.

{% plantuml style="max-width: 100%" aria-label="For the same request, the controller first returns an empty array. The finished implementation returns the list from MoviesService." %}
@startuml
hide footbox
participant "Shell script" as Script
participant Controller
participant "ShowtimeCreation\nService" as Creation
participant MoviesService as Movies

group Stub
    Script -> Controller: List movies
    Controller --> Script: []
end

group Full implementation
    Script -> Controller: List movies
    Controller -> Creation: searchMovies()
    Creation -> Movies: searchMovies()
    Movies --> Creation: movies[]
    Creation --> Controller: movies[]
    Controller --> Script: movies[]
end
@enduml
{% endplantuml %}

The frontend developer can now run the script, check that the server is reachable and the request path is correct, and build the screen users will see when there are no movies.

Of course, if we leave it at that, our frontend developer will be staring at an empty list for the rest of their career, no matter how many movies we add.

### 2.2. Write One More Test

Let's add a few lines to the script to register one movie and retrieve the list again. I've put the title, running time, and other details in `movie.json`.

```sh
TEST "Register a movie" 201 POST /movies \
  -H 'Content-Type: application/json' \
  -d @movie.json

MOVIE_ID=$(echo "$BODY" | jq -er '.id')

TEST "List movies available for scheduling" 200 GET /showtime-creation/movies
echo "$BODY" | jq -e --arg id "$MOVIE_ID" 'map(.id) == [$id]'
```

Even if the API for registering movies already works, the last line fails. We expect to find the ID of the movie we just registered, and our stub always returns an empty array.

Now we work our way down, one step at a time. We have the controller call `ShowtimeCreationService`, which in turn calls `MoviesService`. Once the movie we just registered shows up in the list, the second test passes. The first test, the one that checks for an empty list, should still pass too.

Here's what I like about top-down development. Whether I'm writing the controller or the code that queries the database, I can run the same script. I don't have to go back and edit `main()` every time I write another function.

What did we just do?

We wrote a test, watched it fail, and implemented the functionality to make it pass. That's test-driven development (TDD).

### 2.3. How Much Goes in the Shell Script?

I usually stick to the main flow of the use case in my shell scripts. In this example, I'd follow the movie list with requests to list theaters, look up existing showtimes, and submit the new showtimes. When a frontend developer asks which APIs to call and in what order, I can hand them the script. It makes for pretty good API documentation, and they can run it themselves.

The same script also works as an end-to-end (E2E) test. For example, we can have GitHub Actions start the backend and database in a test environment and then run the script.

```yaml
- name: Start the test environment
  run: docker compose up --build --wait

- name: Run the showtime creation scenario
  run: bash tests/showtime-creation.sh
```

Should the shell script also cover overlapping showtimes? What if there's one conflict? Several conflicts? What if we're scheduling screenings at multiple theaters?

I'm already losing interest in writing that shell script. I'd much rather use a test framework like Jest for cases like these.

## 3. What Should We Test?

### 3.1. Does Each Seat Get Exactly One Ticket?

Let's go back to the first test we wrote.

> generates one ticket per seat when a showtime is added

Reading that name again, I notice something else. Our test passed because we generated three tickets. What if all three were for seat A1?

In [Part 1]({% post_url en/2025-04-01-backend-design-1-en %}), the domain expert told us how much trouble double-booked seats had caused the customer support team. I wonder what they'd make of this test.

This time, let's do what the test name says. We'll add a showtime through the API the administrator uses, then look up the seats on the tickets for that screening.

```ts
it('generates one ticket per seat when a showtime is added', async () => {
    const movie = await registerMovie()
    const theater = await registerTheater(['A1', 'A2', 'A3'])

    await registerShowtime(movie, theater, '10:00')

    const seats = await getTicketSeats(theater, '10:00')
    expect(seats.sort()).toEqual(['A1', 'A2', 'A3'])
})
```

In this example, `registerShowtime()` is a test helper that submits the request and waits for the system to finish adding the showtime.

If we split off TicketCreator now, what do we have to change in this test?

Nothing. The test never called ShowtimeCreator in the first place. This time, if we leave out the line in Worker that generates the tickets, the test fails. It also fails if we generate three tickets for seat A1.

Of course, we could have written this test even if we'd started with the database tables. And we could start with the REST API and still write a test for every function.

I prefer top-down development because **the code I keep running as I work is exactly the test code I want to keep.**

### 3.2. When Should We Write Unit Tests?

If we take the word “unit” in “unit test” to mean a function, it seems only natural to write a test for every function. I think of a unit as a single behavior. Once I know which behavior I want to check, I ask myself where it would be easiest to test.

For example, the system should reject a showtime that overlaps with an existing one. The [use case specification in Part 2]({% post_url en/2025-05-01-backend-design-2-en %}) says we also need to tell the administrator which showtime caused the conflict. Suppose a theater has a screening that runs from 10 a.m. to noon. We can try adding a 10:30 a.m. screening and check that the system identifies the 10 a.m. screening as the conflict.

But as I start implementing `findConflictingShowtimes()`, the function we designed in Part 3, I keep thinking of more cases to check.

- What if the next movie starts at noon, just as the 10 a.m. screening ends?
- What if we add a screening that starts at 9 a.m. and ends at 1 p.m.?
- What if the two screenings run at the same time in different theaters?

Do I want to register a movie, create a theater, submit showtimes, and wait for the job to finish every time I check one of these cases? I'd pass the existing and proposed showtimes straight to the function. In this case, testing a single function saves a lot of work.

Do I also need a separate test to check that Validator calls this function and passes the conflicts back to Worker? We've already tried adding that 10:30 a.m. screening. I'd skip the extra test.

### 3.3. When Jest Becomes a Cursed Sword

Jest offers an impressive number of features that look useful. Try out enough of them, along with all the techniques you come across in books and articles on testing, and soon the tests are more complicated than the code they exercise. Jest started out as a holy sword. We're the ones who put the curse on it.

Mocks are particularly tempting. Suppose we mock ShowtimeCreator to test Worker.

```ts
expect(showtimeCreator.create).toHaveBeenCalledWith(createDto, transactionId)
```

Our earlier refactoring forces us to change this test too. We split one call into two, and now we have to spell out both calls in the test. We still have no way of telling whether we generated three tickets for seat A1.

When do I use mocks? Usually when I need a third-party library or another team's module to behave in a way that's hard to reproduce. To see what a health check reports when Redis is unreachable, for example, I mock `redis.ping()` so it fails. I'd hate to have to shut down Redis every time.

The same goes for the frontend. Would you delete every movie in the database just to see what the screen looks like when the list is empty? If the view and the model are separate, you can have the model return an empty list and see how the view renders it. If you check that screen often, it may be worth saving a snapshot of it in that state.

## 4. Conclusion

In Part 1, I said it was hard to write meaningful tests first without doing some preparation. That's how I ended up drawing use case diagrams to talk about testing. Somewhere along the way, I even managed to squeeze in a Part 3.5.

Do we have to draw all those diagrams to practice TDD on a small project?

Imagine turning to the product manager sitting next to you and asking, “We've got a movie playing from 10 a.m. to noon. What should happen if someone tries to add a 10:30 screening?”

“Don't let them add it.”

“Is it enough to tell them we couldn't add the showtime?”

“No, tell them which screening it overlaps with. That way they can pick a different time and try again.”

We know enough now to name a couple of tests.

```ts
it.todo('rejects a showtime that overlaps with an existing one')
it.todo('tells the administrator which showtime it overlaps with')
```

That's what we wrote under the alternative flow in the use case specification in Part 2. We practically had our test names back then.

> Analysis, design, implementation, and verification should flow naturally into one another.

---

Previous: [Backend Service Analysis and Design (3.5)]({% post_url en/2025-06-11-backend-design-3.5-en %})
