# Pre-client Round Notes

## Naming rules

- Lowercase, hyphen-separated: `event-driven-architecture.md`
- Broad topic first, then specific: `java-multithreading.md`, `aws-sqs-eventbridge.md`
- Images in `assets/`, prefixed with the topic: `java-thread-lifecycle.png`
- One file per topic. Check this index before creating a new file.

## Formatting rules

- One `#` title per file (the topic name).
- Each question is a `##` heading: `## What is X?`. Follow-up questions are `###` under it.
- Files with categories (like `react.md`) use `##` for the category and `###` for questions.
- Put `---` between `##` sections. No `<br>` for spacing.
- Short labels inside an answer (Pros, Example, Advantages) are **bold**, not headings.
- Code, commands, class names and URLs go in backticks or a fenced code block.
- Questions without an answer go to `99-backlog/topics-to-prepare.md`, under their topic.

## Index

| Folder | File | What's in it |
| --- | --- | --- |
| 00-self | [00-introduction.md](00-self/00-introduction.md) | Intro pitch (2-yr, 4-yr, bullet points) |
| 00-self | [project-walkthrough.md](00-self/project-walkthrough.md) | Angular project stack, OAuth/FHIR auth flow, multi-tenant |
| 00-self | [hr-behavioral.md](00-self/hr-behavioral.md) | HR questions, recent challenges, good day / bad day |
| 01-scenarios | [scenario-questions.md](01-scenarios/scenario-questions.md) | Demo failure, env-specific bug, angry client |
| 02-java | [java-core.md](02-java/java-core.md) | Exceptions, diamond problem, abstract vs interface, collections |
| 02-java | [java-multithreading.md](02-java/java-multithreading.md) | Threads, lifecycle, concurrency |
| 03-javascript | [javascript.md](03-javascript/javascript.md) | JS language: scope, prototypes, async, ES6+, DOM (Node.js notes go here too) |
| 03-javascript | [typescript.md](03-javascript/typescript.md) | Interface vs type, typing props/state, generics, untyped API responses |
| 04-frontend | [react.md](04-frontend/react.md) | Auth flow, core React, scenarios, soft skills |
| 04-frontend | [angular.md](04-frontend/angular.md) | Angular performance |
| 04-frontend | [angular-concepts.pdf](04-frontend/angular-concepts.pdf) | Angular reference PDF |
| 05-architecture | [microservices.md](05-architecture/microservices.md) | Microservices vs monolith, boundaries, migration |
| 05-architecture | [event-driven-architecture.md](05-architecture/event-driven-architecture.md) | EDA concepts, events vs commands |
| 06-aws-devops | [aws-sqs-eventbridge.md](06-aws-devops/aws-sqs-eventbridge.md) | SQS, EventBridge, how they work together |
| 06-aws-devops | [deployment-strategies.md](06-aws-devops/deployment-strategies.md) | Blue-green, canary |
| 07-database | [database.md](07-database/database.md) | Zero-downtime schema changes |
| 08-domain | [healthcare-fhir.md](08-domain/healthcare-fhir.md) | FHIR, resources, search, HAPI FHIR, Epic/Cerner, SMART on FHIR |
| 99-backlog | [topics-to-prepare.md](99-backlog/topics-to-prepare.md) | Topics still to prepare and questions still unanswered |

## Revise before a call

1. `00-self/00-introduction.md` and `project-walkthrough.md`
2. `01-scenarios/scenario-questions.md`
3. Topic files that match the client's stack
4. `99-backlog/topics-to-prepare.md`: what's still open
