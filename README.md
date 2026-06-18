# Evention Backend

> A ticket management backend project built from domain rules first.

Evention is a personal backend project for a ticket management system.

This project is currently in the **domain implementation stage**.
Instead of starting with Spring Boot, controllers, databases, or APIs, Evention is being built from the core domain rules first using plain Java.

The goal is to design and implement the business logic clearly before connecting the application layer, persistence layer, and Spring Boot infrastructure.

---

## Project Purpose

Evention is a backend project created to practice:

* Domain-Driven Design
* Test-Driven Development
* Business rule based implementation
* Clean domain modeling
* Incremental backend development

The project does not try to complete the whole system from the beginning.
Instead, it grows step by step by defining domain rules, writing tests for those rules, and implementing only the necessary domain logic.

---

## Current Development Stage

Evention is currently implemented with **plain Java only**.

Spring Boot has not been introduced yet.

The current focus is:

1. Define domain rules
2. Write tests for those rules
3. Implement domain objects and domain behavior
4. Refactor the model as the domain becomes clearer
5. Connect Spring Boot later after the core domain becomes stable

This approach helps keep the domain logic independent from frameworks.

---

## Domain First Approach

In this project, a domain rule is treated as a business constraint.

A domain rule usually answers this question:

> What must not happen in this system?

For example:

* A non-maintainer must not change ticket status.
* A non-project-member must not write comments.
* A non-author must not edit a comment.
* A project must not remove its final owner.

Each rule is implemented as domain logic and verified through tests.

---

## Project Structure

```text
evention-backend/
├── src/
│   └── main/
│       └── java/
│           └── com/leon/evention/
│               ├── comment/
│               │   └── domain/
│               ├── member/
│               │   └── domain/
│               ├── project/
│               │   └── domain/
│               └── ticket/
│                   └── domain/
│
├── notes/
│   ├── What I learned.md
│   └── project/
│       └── Domain Rules.md
│
└── README.md
```

---

## Main Domains

### Ticket

The ticket domain manages ticket creation, status changes, and comments.

Current ticket rules include:

* Only project members can create tickets.
* Only project maintainers can change ticket status.
* Only project members can write comments.
* Only the comment author can edit their own comment.

Example:

```java
public static Ticket open(Project project, Member actor) {
    if (!project.isProjectMember(actor)) {
        throw new UnauthorizedTicketOperationException();
    }
    return new Ticket(project);
}
```

This code shows that ticket creation is not just a simple constructor call.
It is protected by a domain rule: only a project member can open a ticket.

---

### Project

The project domain manages project members and their roles.

Current project rules include:

* Only the project owner can add members.
* Only the project owner can remove members.
* A member cannot be added twice to the same project.
* A project cannot remove a non-project-member.
* A project cannot remove its final owner.

---

### Member

The member domain represents users who participate in projects and perform actions such as creating tickets, changing ticket status, or writing comments.

---

### Comment

The comment domain represents comments written on tickets.

Current comment-related rules are handled through the ticket domain:

* Only project members can write comments.
* Only the original author can edit a comment.

---

## Notes

This repository also contains personal learning notes in the `notes/` directory.

These notes are not simple theory summaries.
They are records of things I struggled with, learned, and clarified while building the project.

Examples:

```text
notes/
├── What I learned.md
└── project/
    └── Domain Rules.md
```

### What I learned

This note contains core lessons learned from building Evention with DDD and TDD.

Example topic:

* What a domain rule actually is
* Why domain rules often appear as failing cases
* Why not every feature is a domain rule

### Domain Rules

This note tracks the current domain rules and their implementation progress.

It works as a living document for the project’s business logic.

---

## Development Philosophy

Evention is built with the following philosophy:

```text
Domain rule → Test → Domain logic → Refactoring → Expansion
```

The project does not start from APIs or database tables.

Instead, it starts from questions like:

* Who is allowed to perform this action?
* What should be rejected?
* What state change is valid?
* What rule should protect this domain object?

This helps the backend grow from the actual business logic rather than from technical layers first.

---

## Why Spring Boot Is Not Used Yet

Although this is a backend project, Spring Boot has not been added yet intentionally.

The reason is that the current goal is not to build REST APIs quickly.
The current goal is to make the domain model clear first.

Spring Boot will be introduced later when the core domain rules become stable.

Planned future layers:

* Application services
* REST controllers
* Persistence layer
* Database integration
* Authentication and authorization
* API documentation

---

## Tech Stack

### Currently Used

* Java
* JUnit
* DDD-style domain modeling
* TDD-style implementation

### Planned

* Spring Boot
* Spring Data JPA
* Database integration
* REST API
* Authentication
* Deployment

---

## Current Domain Rules

### Ticket Scope

* Non-maintainer cannot change ticket status
* Non-project-member cannot write comments
* Ticket cannot allow non-author to edit comment
* Ticket cannot be created by non-project-member

### Project Scope

* Non-project-owner cannot add members to project
* Non-project-owner cannot remove members from project
* Member cannot be added twice to project
* Project cannot remove non-project-member
* Project cannot remove final project-owner

---

## Roadmap

* [x] Define basic project, member, ticket, and comment domains
* [x] Implement ticket creation rule
* [x] Implement ticket status change rule
* [x] Implement comment creation rule
* [x] Implement comment update authorization rule
* [x] Organize domain rule notes
* [ ] Add more ticket lifecycle rules
* [ ] Refactor domain model based on test feedback
* [ ] Introduce application service layer
* [ ] Connect Spring Boot
* [ ] Add persistence layer
* [ ] Build REST APIs
* [ ] Add API documentation

---

## What This Project Shows

This project is not just a CRUD practice project.

It shows the process of building backend logic from domain rules:

* Understanding business constraints
* Converting rules into tests
* Implementing behavior inside domain objects
* Keeping framework code separate from domain logic
* Growing the backend step by step

Evention is still in progress, but the current goal is clear:

> Build the domain correctly first, then connect the framework later.
