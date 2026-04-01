# Legacy Refactoring

Welcome to **Legacy Refactoring**.

This organization contains multiple repositories, each representing the **same intentionally bad legacy payment system**, implemented in a different programming language.

Repository pattern:

* `https://github.com/Legacy-Refactoring/[lang]`

Examples:

* `https://github.com/Legacy-Refactoring/php`
* `https://github.com/Legacy-Refactoring/go`
* `https://github.com/Legacy-Refactoring/python`
* `https://github.com/Legacy-Refactoring/java`
* `https://github.com/Legacy-Refactoring/csharp`
* `https://github.com/Legacy-Refactoring/rust`

---

## Purpose

The goal of this project is simple:

You are given a legacy payment system that is badly structured, poorly modeled, difficult to maintain, and full of architectural, domain, security, and data design problems.

Your job is to **refactor it properly**.

This is not a toy task.
This is not a framework-building exercise.
This is not about renaming variables and pretending the system is now clean.

The purpose is to practice transforming a bad system into a professional one.

---

## What You Are Expected To Do

You should refactor the system so that it:

* supports modern engineering standards
* follows current best practices
* uses strong software design principles
* applies appropriate patterns where they add real value
* has a clear and maintainable architecture
* is scalable both **vertically** and **horizontally**
* is easier to reason about, test, extend, and operate
* has proper boundaries between layers and responsibilities
* handles data, money, statuses, and flows correctly
* improves security, reliability, maintainability, and observability

You are expected to think like an engineer working on a real production modernization effort.

---

## Your Refactoring Goals

A strong solution should include most or all of the following:

* define a clear architecture for the application
* separate responsibilities properly
* improve database access patterns
* improve transaction handling
* improve domain modeling
* improve payment lifecycle handling
* improve refund and chargeback handling
* improve fraud/risk related logic
* improve logging and error handling
* improve secret handling and sensitive data handling
* improve configuration management
* improve maintainability and readability
* improve performance where appropriate
* make the system easier to scale and evolve

You should not only fix code style.
You should fix the system.

---

## Testing Requirements

You are expected to add proper tests as part of your solution.

This includes, where appropriate:

* unit tests
* integration tests
* application/service-level tests
* database-related tests
* regression tests for broken legacy flows

Your tests should prove that the refactored system works and that important business flows are protected.

---

## Documentation Requirements

You are expected to document your work clearly.

At minimum, your solution should explain:

* what was wrong with the original system
* what you changed
* why you changed it
* what architectural decisions you made
* what tradeoffs you accepted
* how to run the solution
* how to run the tests
* what still remains as future work, if anything

Clear documentation matters.

---

## Expected Workflow

### 1. Fork the repository

Fork the language repository you want to work on.

Example:

```bash
# example target repository
https://github.com/Legacy-Refactoring/php
```

### 2. Clone your fork

```bash
git clone https://github.com/YOUR_USERNAME/php.git
cd php
```

Replace `php` with the language repository you chose.

### 3. Create a working branch

```bash
git checkout -b refactor/initial-modernization
```

### 4. Analyze the legacy system

Before changing things blindly, understand:

* current flows
* obvious bugs
* architectural problems
* schema issues
* risky areas
* scaling limitations
* missing boundaries

### 5. Refactor the system

Refactor the repository using the standards described above.

### 6. Add tests

Add the tests needed to validate the new implementation.

### 7. Document your solution

Document what you changed and why.

### 8. Commit your work clearly

Write meaningful commit messages.

### 9. Push your branch and open a pull request

```bash
git push origin refactor/initial-modernization
```

---

## Commit Message Guidelines

Do not use vague commit messages such as:

* `fix stuff`
* `changes`
* `update`
* `done`
* `final`

Your commit history should clearly explain what was solved.

Good examples:

* `refactor: separate payment application flow from database access`
* `fix: normalize payment status transitions and retry handling`
* `feat: add unit and integration tests for refunds and chargebacks`
* `refactor: replace ad-hoc legacy flow with layered architecture`
* `docs: document architecture decisions and migration approach`
* `test: add regression coverage for broken legacy payment scenarios`

A reviewer should be able to understand your journey by reading the commit history.

---

## Important Notes

* The legacy project is expected to contain errors.
* The legacy project is expected to contain bad design decisions.
* The legacy project is expected to contain poor structure.
* The legacy project is expected to contain architectural, domain, and implementation problems.
* You are expected to identify and solve them.

Do not assume the existing system is correct.
Do not preserve bad decisions just because they already exist.
Do not add unnecessary complexity just to make the code look “senior”.

Use judgment.

---

## What Success Looks Like

A strong submission should demonstrate that you can:

* understand a broken system
* define a modernization strategy
* refactor safely and thoughtfully
* improve architecture and code quality
* add meaningful tests
* write clear documentation
* make the system more scalable and maintainable
* communicate your engineering decisions clearly

---

## Final Note

This challenge is intentionally uncomfortable.

That is the point.

Take the system seriously.
Treat it like a real legacy modernization project.
Be honest in your decisions.
Explain your tradeoffs.
Leave the codebase better than you found it.

Good luck.
