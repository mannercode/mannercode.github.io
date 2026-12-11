---
layout: post
title: "Why AI Coding Is Hard and How to Approach It"
date: 2026-11-18 00:00:00 +0900
lang: en
description: "A developer’s experience with AI coding, from designing work and writing tests to sharing responsibility and launching a ticketing service."
translation_key: ai-coding-challenges-and-practices
redirect_from: /2026/11/18/ai-coding-part2-en.html
---

## Introduction

AI has changed how we develop software. Not long ago, it was hard to build even a simple service without a developer. Now AI makes it much easier to turn an idea into working software. Some developers are finally starting projects they’d only ever thought about. People with no programming background are building and running services on their own.

Not everyone welcomes the change. Some developers say AI is ruining their projects. They ask for one feature and get a pile of unnecessary code along with it. By the time they’ve worked out what to keep and what to throw away, they could have written it themselves.

How much to hand over to AI depends on the project. A team without a developer might have AI do everything from design to implementation. Even with a few technical shortcomings, that can be a good choice if it serves the project’s purpose.

Here I want to look at projects that do have a developer. What work should we give AI, and how should we give it that work?

## 1. What It Takes to Code with AI

In sheer implementation speed, AI can keep pace with a team of ten or more developers. If features arrive that quickly, what skills and experience does the developer need?

I’d start with three.

### 1.1. Top-Down Development

#### One Developer at the Next Desk

Imagine a small startup with one developer and one product planner building a used-car marketplace. What does the developer do first?

Some developers would start with the database schema. They create a `cars` table with columns for the data they expect to need. Since users will have accounts, they also create a `users` table and make `cars.owner_id` reference `users.id`.

While building the listings screen, the developer asks the planner at the next desk whether it only needs to show details about the cars. The planner asks to see the owner’s name as well. The developer joins the two tables and implements `GET /cars`. Starting with the database and building the listing API on top of it is one example of bottom-up development.

This works well enough on a small project where the two can talk whenever they need to. They can build quickly and settle questions about the requirements as they go.

![Implementation proceeds upward from the database schema through the backend lookup to GET /cars. The service calls the repository to retrieve cars and their owners.]({{ '/assets/aicode/part2/used-car-bottom-up-en.svg' | relative_url }})

#### Ten Developers Half a World Away

Now imagine ten developers on the other side of the world building the same marketplace together. Because of the time difference, their workday starts after the system designer has gone home.

If a developer asks, “Should the listing show the owner’s name too?”, the answer won’t come until the next day. Waiting whenever a requirement is unclear or conflicts with existing code holds up the work. Guessing can mean doing it twice.

Before handing out the work, the designer talks to the planner about how searching for a car or buying one should work. The designer then specifies the APIs and libraries the developers will need.

Working from requirements through design to implementation is top-down development.

#### The Developer Becomes the Designer

In this example, you’re the designer. The ten developers taking on the work are AI agents.

To give AI that much work and make good use of it, you need to be a capable designer. If you’re used to building from the bottom up and suddenly find yourself in charge of design, it’s understandable that AI coding feels hard.

One thing that helps is to let AI draft a design for you to review. Making requirements concrete on a blank page can be surprisingly hard. It’s usually easier to read a draft and change it.

I describe the top-down approach in more detail in [Backend Service Analysis and Design]({% post_url en/2025-04-01-backend-design-1-en %}).

### 1.2. Test Automation

#### When Developers Check Their Own Work

Picture the small startup with one developer building a used-car marketplace.

The developer is working on `GET /cars`, the API that lists the cars. The code is written and the database is ready.

What’s next?

The developer needs to check that `GET /cars` works as expected. They start the service and cautiously run `curl localhost/cars`.

Of course, things rarely work on the first try. The developer fixes the error and runs `curl localhost/cars` again. This time the result looks right.

Running `curl localhost/cars` every time is a nuisance. One developer can only write code so fast, though, and the command takes up a small part of that time. A nuisance is about all it amounts to.

#### When the Designer Checks the Work

The next morning, the designer gets back the features assigned the day before. The used-car listing API is among them. The design document spelled out everything it was supposed to do.

What should the designer do now?

Check that the listing API works as designed. The designer starts the service and cautiously runs `curl localhost/cars`.

Does it work? Of course it doesn’t. Things rarely work on the first try.

The designer records what happened and asks the developer for a fix. It’ll be another day before the designer can check it. A complicated API can take several rounds of this.

#### Communicating the Design Through Tests

To avoid those rounds of checking and rework, the designer could have specified what `curl localhost/cars` should return when first assigning the work. Two people can look at the same response and reach different conclusions about whether it’s correct.

There’s a more precise way to say “run `curl localhost/cars` and check what comes back” in a developer’s own language.

```ts
describe('when there is a used car', () => {
    var car

    before(()=>{
        car = createUsedCar()
    })

    it('returns the list of used cars', () => {
        const res = fetch('http://localhost/cars')

        expect(res.status).toBe(200)
        expect(res.body).toEqual([car])
    })
})

describe('when there are no used cars', () => {
    it('returns an empty list', () => {
        const res = fetch('http://localhost/cars')

        expect(res.status).toBe(200)
        expect(res.body).toEqual([])
    })
})
```

A test like this serves as an executable design document. Leave the empty case open and AI might return `404 Not Found`. If the designer specifies `200 OK` and an empty list, `[]`, the developer can implement that behavior and use the same test to check it.

Now remember that there are ten developers. They might add or change dozens of APIs in a day. How do you know the ones that worked yesterday still work? With the designer’s expectations written down as tests, the developers can check existing behavior every time they change the code.

#### Why Writing Tests Is Hard

Writing a test first and implementing the behavior it describes is test-driven development (TDD). TDD can feel unfamiliar if you have little experience with top-down development.

It takes thought and experience to write efficient tests. That’s another reason AI coding can be hard.

### 1.3. Experience Launching and Running a Service

AI quickly builds the features you need. You try them and they work pretty well. There are a few minor bugs. Is it time to launch?

I think you should fix every bug you know about before launch. Some developers say a few are inevitable. But an error you saw just once during development can happen several times a day once enough people use that feature.

A wave of previously undiscovered bugs can surface right after launch. Add the ones you knew about and put off, and the team can struggle to keep up. If the damage keeps spreading, you may have to take the service offline until you get it under control.

Even if you do your best, it’s hard to satisfy the people who use a service open to the public. Developers need high standards for quality.

## 2. How AI Coding Changes Development

This section looks at how development practices can change with AI coding.

### 2.1. Development Strategies

Here are a few approaches that AI makes possible.

#### Product Planners Implement Their Own UIs

Product planners can use AI to implement the interfaces they envision. By explaining their ideas, they can create screens and user flows, then interact with them to clarify required features and missing business rules.

Developers set up the project so that planners can ask AI for changes and run the updated screens. If the backend is not ready, the screens can run with sample data. Developers resolve environment or execution problems that block progress.

#### Develop a Prototype and Production System in Parallel

We can go further by developing a prototype and production system separately, in parallel. Previously, maintaining two projects required more people and time. Now a planner can build and modify the prototype directly with AI, reducing the developer's workload.

The planner and developer use the prototype to agree on the scope and priority of features for the production system. The developer refines their business rules, designs the APIs and data structures, and delegates implementation to AI. While the developer tests the features and gets them ready for production, the planner can keep experimenting with new ideas in the prototype.

#### Take Full-Stack Responsibility for Several Services

Implementing both frontend and backend manually requires learning many technologies and understanding a great deal of code. Teams have therefore often used separate frontend and backend developers, allowing each to focus on their area.

When AI handles implementation, one developer can be responsible for both. The developer designs the behavior and interfaces from the screens through the APIs to the database, then reviews and integrates the implementation of each part.

Just as AI helps us work across technology stacks, it also lets us develop several services in parallel.

#### Changes in Who Leads Development

Implementation used to take considerable time, and revising an approach after trial and error was expensive. The development team's judgment therefore carried weight in decisions about feature scope and development methods. Nondevelopers found technical judgments difficult to assess, which could give the team's position even more influence.

Depending on the project, a product planner may now lead development by implementing and revising ideas directly with AI. The developer reviews the results and improves the structure and quality needed for production.

There is no fixed arrangement. We need to keep considering which approach works best in the current situation.

### 2.2. Task Management

Teams that plan and review work in regular cycles, such as Scrum, can adjust task management to reflect AI coding's implementation speed and changing division of responsibilities.

#### Larger Work Items

Previously, even a single feature involved collaboration between a planner and several developers, and implementation took considerable time. Work was tracked in relatively small items to divide responsibilities and monitor progress.

With AI coding, one person can cover a wider scope in less time. Work previously split across several people can therefore be combined into larger items.

Suppose developing product search takes about five days and is divided into these tasks:

- Design the product search API
- Implement the product search API
- Implement the search screen and integrate the API

If one person can use AI to complete design, implementation, and verification within a day, tracking the process as one work item is more efficient. It can remain one item in the task tracker while being divided into smaller assignments for AI as needed.

#### Shorter Iterations

When AI finishes work faster, we also need to reconsider how often results are reviewed and the next tasks are selected.

If a planner first uses AI to create something that works and then requests a technical review, meetings to explain and confirm screens and user flows can be reduced or skipped. Exchanging results and review comments on work items allows follow-up work to be decided without waiting for a regular meeting.

If reviews and discussions can happen as needed, teams can shorten or remove fixed iteration cycles, review completed work, and move on to the next task. Verified changes should still be integrated continuously so that the system remains usable.

#### Automating Task Management

Connecting AI to a task tracker reduces the need for developers to relay each task or copy results between tools. AI can read work items directly and update their status and results.

On one project, I had AI post its completion report as a comment on the work item and update its status. Here are some of the cards from our GitHub Projects board, translated into English. [Original screenshot]({{ '/assets/aicode/part1/github-projects.png' | relative_url }})

[![English rendering of the project’s Kanban board. Tasks are grouped under Todo, In progress, and Done, with their issue numbers, labels, and priorities.]({{ '/assets/aicode/part2/github-projects-en.svg' | relative_url }})]({{ '/assets/aicode/part2/github-projects-en.svg' | relative_url }})

Keeping completion reports on their work items brings requirements, changes, and verification results together. It also reduces the need to accumulate separate task reports as documents in the code repository.

After completing a task, AI can check priorities and whether prerequisites are complete, then choose and process the next task. Problems and follow-up work discovered along the way can be registered and linked to related tasks, with matters requiring human judgment flagged.

Agents can also exchange requests and responses through work items. Having one AI handle both frontend and backend reduces coordination. If separate agents are needed, the frontend agent can request an API or change through a work item, and the backend agent can record the result. The frontend agent then uses that result to continue integration.

In this way, the task tracker can become a control center for assigning work to multiple AI agents, tracking progress, and reviewing results.

### 2.3. Design

#### Less Work to Get a Design Started

AI makes it easier to begin a design and make it concrete. Turning abstract requirements into a design from a blank page can feel daunting. But describing the desired features and constraints to AI gives you an initial design. Developers can review it to identify missing requirements and refine the structure.

How we receive requirements has changed too. Previously, frontend and backend developers sometimes had to start implementing simultaneously based only on a planner's explanation. Without concrete screens or user flows, each had to anticipate the necessary behavior, making API and system design difficult.

Now planners can use AI to build working screens that demonstrate their ideas. Developers can run those screens, examine the user flows and required behavior, and use them to define APIs and business rules.

Revising designs can also be less burdensome. With manual coding, large-scale refactoring took considerable time and effort, encouraging more cautious design. With a solid test suite, however, AI can reduce the cost of refactoring. Refining a design when requirements become clear may be more efficient than trying to anticipate uncertain requirements in advance.

When I delegate design, AI still seems like a convincing imitator. I therefore do not recommend leaving both design and review entirely to AI agents. If no experienced developer is available to review a design, though, having another AI review it may be the next-best option.

#### Analyzing Existing Projects

The way we use UML can change as well. If screens and APIs make behavior sufficiently concrete, we may need less of the step-by-step process of organizing requirements with UML.

I now use UML more often to analyze projects I have just joined than to design new ones. When asked to analyze something, AI often responds in prose. Asking it to draw complicated or unclear parts in UML has made component relationships and behavioral flows much easier to understand.

If the code is so tangled that even UML does not clarify its structure, rebuilding may be worth considering. An existing working product can serve as the basis for identifying required features and delegating everything from analysis to implementation. When the required functionality is clear, rebuilding with AI may be faster than continuing to patch the existing code.

### 2.4. Testing

#### Backend

AI also reduces the burden of writing tests. Describe a task, and it can produce both a draft design and test code.

Developers often say that reviewing AI-written implementation code is difficult. Tests are like a steering wheel for AI. For backend work, it is more efficient to leave implementation code to AI as much as possible and focus on reviewing and improving tests.

AI tends to write more tests than necessary. Without review, meaningless or redundant tests accumulate and execution slows down. Tests coupled to internal implementation are particularly troublesome: a small implementation change can require updates to many tests. Tests intended to support refactoring become a burden instead.

How many tests should we write? There is no fixed answer. I keep test code as short as possible while maintaining 100% coverage. I use coverage to check whether I have missed anything that should be tested.

Some consider 100% coverage excessive, but I disagree, at least for backend code. I exclude code that has no meaningful reason to be tested, documenting why, and test the rest without omissions. Since AI coding makes writing tests easier, I wonder whether this standard could apply to most projects.

I do not often run load tests to measure system limits, but I run concurrency tests around the clock on a spare PC. Even a small change can introduce concurrency problems, which are difficult to reproduce and diagnose and can have severe consequences such as data corruption.

#### Frontend

I write very few frontend tests. In my experience, their benefits do not justify the work of updating them as screens change. When nondevelopers use AI to build a frontend, expecting them to write and maintain tests is also unrealistic.

Instead, I run monkey tests—randomly repeating clicks and inputs—around the clock to catch exceptions caused by unexpected sequences of actions. They cannot find every error, but their low maintenance cost as screens change makes them cost-effective.

These methods are only examples. A testing strategy should fit its project.

### 2.5. The Development Environment

#### Managing Code Quality

AI generates code so quickly that developers can no longer review every change themselves. Maintaining code quality requires greater reliance on tools that enforce coding rules, such as linters and formatters.

Small development teams may previously have lacked the capacity to configure these tools carefully. Now they can describe the rules they need and ask AI to configure them.

For example, I prefer a backend architecture with small services and restrictions on dependencies between them. I used to check for violations manually. When I explained the rules to AI and asked whether a linter could enforce them, it configured the checks immediately. Without AI, I would not have known this was possible.

Use the linter's existing rules where possible, and add custom rules when an essential check is missing.

For aspects that are difficult to check with a linter, define review criteria and have AI periodically inspect the whole project.

#### Repositories and Workspaces

Repositories used to be divided by responsibility, such as frontend and backend, so each developer could focus on their own code and development environment.

If one AI handles both frontend and backend implementation, however, a monorepo containing the related projects is convenient. It can change an API and the screens that call it together, keeping the related changes in one commit.

Workspaces, like repositories, are better unified. What matters is an environment where AI can finish its assigned work without human intervention.

**A kiosk app and its backend**

> In a recent project, the Android kiosk app and backend had separate workspaces. The app had to run on the development PC, while the backend ran on a remote server.
>
> I needed to check that the backend correctly handled a payment made in the app. The two workspaces had separate AI agents, so I had to coordinate their work.
>
> As a workaround, I had the agents use a task board to request work from each other and respond to those requests. In hindsight, it would have been easier to combine the repositories and workspaces so one agent could modify and verify both the app and backend.
>
> ![In separate workspaces, the app and backend agents exchange requests and results through a task board. In the proposed unified workspace, one agent modifies and verifies both.]({{ '/assets/aicode/part2/unified-ai-workspace-en.svg' | relative_url }})

## 3. What to Avoid in AI Coding

### 3.1. Simply Relaying AI's Answers

If a step consists only of forwarding AI's answers without reviewing them, consider whether that step can be removed.

For example, a team lead may ask AI to plan work or identify project improvements, then forward the answer unchanged to team members. In that case, it would be better to give the team members the original prompt.

Some developers also report completion as soon as AI does, without verifying the result. This shifts verification to other people and harms the team.

Once, a team member insisted that he was right because “someone I know said so.” I was momentarily at a loss. What was I supposed to do with an endorsement from someone I did not even know?

Now people say, “AI said this is right.” Using an unreviewed AI opinion as evidence is another form of merely relaying its answer.

Developers should remember that continually forwarding AI's responses can make their own role unnecessary to the team.

### 3.2. Generating Pointless Documentation

I often see both developers and nondevelopers using AI to document every small detail, as if making up for years of frustration with poor development documentation.

I think there are two main reasons for unnecessary documentation.

One is the belief that having a document is better than having none: a vague hope that it will help someone.

The other is avoiding responsibility: being able to say that the information was documented and that anyone who missed it is at fault for not reading it.

In both cases, the people creating the documents often do not read them themselves.

Documentation that cannot be executed should be kept to a minimum. There is no guarantee it will be updated whenever the code changes.

Instead of describing rules and procedures in documents, it is better to write scripts, configure linters, or create tests.

Information worth documenting includes the overall architecture and design intent: things that are hard to infer from code alone and do not change easily.

Keep individual tasks' progress and completion reports in the task tracker.

With AI coding, you can ask AI a question and have it analyze the code whenever needed, so the source code itself serves as documentation. Information that is easy to obtain by analyzing the code should not become a separate document.

### 3.3. Rolling the Dice

Team leads usually assign work with each person's abilities in mind. They occasionally assign a task beyond a team member's current abilities, but in that case they do not blame the person for failing.

Some developers complain bitterly when AI's output disappoints them. If the result differs from what you expected, examine what may have been wrong with your instructions.

Asking AI to redo a task until you like the result, without addressing the cause of the problem, is like rolling dice. A few retries may produce what you want today, but as the project becomes more complex, you will need increasingly good luck.

The more you rely on luck, the more control passes to AI. Eventually, steering the project as you intend becomes difficult.

### 3.4. Allowing Access to Production

Some people give AI access to production and ask it to deploy changes or respond to incidents. But AI can make mistakes at any time.

You might think blocking database access is enough. Yet AI could modify backend code and change data through the application.

Read-only access is not grounds for complete confidence either. A permission error may have included write access, or another tool or account may still allow modifications. AI might try another route to finish its task and cause unintended changes.

If AI can access production, assume that some kind of incident will eventually occur.

Human error or defects can defeat safeguards, so safeguards need multiple layers. The starting point is preventing AI from accessing production.

### 3.5. Joint Coding Area

When we wrote all the code ourselves, people tended to have fairly clear areas of responsibility, such as frontend or backend. It was hard for one person to know an entire project inside out. Now that AI handles implementation, our areas of work can easily overlap.

Suppose the lead on a used-car marketplace puts one developer in charge of sales and another in charge of search. Both can change the rule for which listings are visible. The lead hasn’t said who owns that rule when something goes wrong. The team agreed to hide reserved cars from search, yet a car someone just reserved still shows up. The search code only filters out cars marked as sold.

The sales developer thinks, “The reservation status changed correctly. Search will take care of it.” The search developer thinks, “Whoever built reservations will finish the job,” and moves on.

Meanwhile, the developer building new-listing alerts calls the search API with a user’s saved filters. Now that reserved car shows up in an alert, too. When ownership is unclear, the faster we add features with AI, the faster the quality of the service slips.

![Sales developer A and search developer B can both change the backend listing visibility rule. B and alerts developer C can both change the saved search filters in the database.]({{ '/assets/aicode/part2/fullstack-edit-overlap-en.svg' | relative_url }})

I wish the two developers had done more when they saw the bug. But the lead who divided up the work bears the most responsibility. If the lead thinks the job is done once A has sales and B has search, that’s managing for the lead’s own convenience. Blaming the two developers afterward is worse.

### 3.6. Asking AI for Trouble

The developer is busy with something else and the AI is sitting idle. Might as well give it something to do. “Look through the whole codebase and see what you can improve.”

AI will sometimes report even the smallest things as problems. Pick one and ask why it’s a problem, and this time it says there’s nothing wrong.

It feels as though giving AI something to do ought to help. To my mind, that’s asking for trouble.

## 4. Is Vibe Coding a Good Idea?

Vibe coding is one way to code with AI. You barely look at the code it writes. You run it, see what happens, and ask for the next change. Keep adding features that way and it’s easy to miss how complicated things have become behind the screen.

The ticketing service I worked on began with a month of vibe coding by the company’s CEO, who wasn’t a developer. Once the screens for managing events and checking sales were in place, the CEO said all that was left was to hook up a kiosk. We were able to launch because I joined the project after that first month and continued developing the service.

### 4.1. One Payment List, Five Ledgers

At the box office, payments for admission tickets appeared right alongside purchases of exhibition catalogs. A review of the database schema showed that each sales feature recorded its transactions in its own ledger. The system brought the five ledgers together only when a clerk opened the payment list.

![Admission tickets, merchandise and catalogs, third-party orders, memberships, and exhibition tours each have their own ledger. The clerk sees a single payment list.]({{ '/assets/aicode/part2/sales-ledgers-en.svg' | relative_url }})

> Could you print me another receipt for the catalog I bought yesterday?

To the clerk, that’s one receipt to print. To find the original transaction, the software needed an order number for a ticket purchase or a payment number from the merchandise ledger for a catalog. Whenever developers changed how refunds or reconciliation worked, they had to account for a different set of rules for each product.

## 5. Getting Better at AI Coding

If AI handles implementation, what should developers learn, and what experience should they build?

### 5.1. Focus on Software Engineering Fundamentals

Until last year, I told team members interested in practices such as design patterns and TDD that studying them would bring little recognition or fair evaluation.

Few developers understand software engineering well enough to assess that ability properly. An interest in design patterns could even be viewed negatively. Developers familiar with a variety of technologies—React, Vue, Java, Node.js—were often valued more highly.

Software engineering was important before, of course. Its importance was simply less apparent in small projects.

AI completely changed my view. Keeping up with its implementation speed requires software engineering skills such as design and test automation. Meanwhile, it has become difficult to compete with AI on implementation technologies such as React or Java.

Software engineering is particularly difficult because its areas of knowledge are interconnected. Applying TDD in an object-oriented project, for example, requires a deep understanding of OOP, analysis, and design. Without understanding the connected concepts, applying a technique may do little to improve productivity.

AI may have made development easier, but it has raised the level of skill required of developers.

### 5.2. Write Code Yourself

With AI doing the implementation, opportunities to code manually have almost disappeared. But we still need the experience of writing code and thinking through what could go wrong, the strengths and weaknesses of the current structure, and whether a better structure is possible.

From functions and classes to modules and systems composed of several services, good structure follows shared principles: low coupling and high cohesion. The thinking developed through manual coding also informs decisions about larger structures. That experience allows you to anticipate problems without reading every line AI writes and to direct it to investigate.

You also need to write tests yourself to understand what makes them efficient and meaningful. Without that experience, you may struggle to recognize a problem even as AI produces mountains of useless tests.

Repeatedly building only the initial version of a new project can leave you revisiting the same questions. I recommend gaining experience by repeatedly improving the structure of one project.

Once a project works without problems, you may see no reason to change it further. In a learning project, however, what matters is how well it is built. There is no end to building it better. Even when repeated revisions feel tedious, keep examining what could be improved.

There are no shortcuts to learning. You grow by thinking problems through.

## 6. Closing Thoughts

AI has not fundamentally changed the development process. Analysis, design, implementation, and verification remain. The change feels substantial to individual developers because what they personally need to do has changed.

When implementing manually, we could get work done by concentrating on the language or framework used in our own area. On small projects, methods such as TDD were not essential, and even with insufficient design, we could somehow resolve problems by editing the code ourselves.

Design, test automation, and systematic task management were already more necessary on large projects. Now, even a project developed by one person delegating implementation to AI can grow rapidly. The fundamental difficulty of AI coding is that individual developers are suddenly expected to have the skills to handle that scale.

As AI coding becomes widespread, anyone can develop software to some extent. A developer's value in this environment lies in the ability to steer AI in the intended direction. The place for developers who merely follow AI without judging or verifying its work will quickly disappear.

## Some Personal Thoughts

Will developers disappear?

People who used to ask “Can AI replace developers?” now ask when it will happen.

With further progress, the profession of software developer may eventually disappear. But I suspect that if AI can fully replace developers, few other occupations will remain either. If you enjoy development, there is reason to keep going.

Are junior developers no longer needed?

We hear about reduced entry-level hiring not only in software but also in law and accounting. I think AI has reduced immediate demand for people, rather than eliminated the need for juniors.

As development becomes easier, projects will grow larger, and developers capable of managing that scale will remain necessary.

Until now, many people have found developer jobs after completing a six-month training course. In the future, even studying hard through a four-year university degree may not be enough to acquire the necessary skills. Personally, I welcome the shift toward greater professional expertise.

Can junior developers compete with senior developers?

Experience with several languages and frameworks does not provide a major advantage in AI coding. Among the senior developers I have met, few have consistently developed software engineering skills such as design and testing. I believe juniors who acquire those skills have a chance to compete.

Related reading · [What Happened When We Started Coding with AI]({% post_url en/2026-09-20-eight-months-of-ai-coding-en %})
