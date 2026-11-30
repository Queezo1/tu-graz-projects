# TU Graz Projects

Overview of the programming projects from my Software Engineering and Management studies at TU Graz.

**The source code of these projects is intentionally not published here.** The courses ask students not to share their solutions, and the assignment texts and tests belong to the university. I am happy to walk through the code in an interview or give access on request.

For projects that are fully my own, see my other repositories: `vinted-monitoring-bot` and `claude-multi-agent-web-hub`.

## Chess++ (C++20, team of three, OOP1)

A chess variant with modified rules and special piece powers, driven by config files and terminal commands.

- Object-oriented design: piece hierarchy with inheritance and virtual functions, a custom exception hierarchy with exit codes, command handling, game state and main loop.
- Our team was the first to pass all test cases.
- Afterwards I worked on a chess AI with alpha-beta pruning and a time-limited depth search.
- Tech: C++20, clang++, Make.

## Only One Prevailing (C++, individual, OOP1)

A card game for 2 to 5 players with action cards and ration management.

- Classes, inheritance, virtual functions, constructors and destructors, strings and file streams, `std::vector`.
- Tech: C++20, Make.

## Notebooks REST API (Java, OOP2)

A REST API for notebooks and their entries with request validation and structured error responses through a global exception handler.

- Tech: Java, Spring Boot 4.1, Jackson, Hibernate, PostgreSQL driver, Maven. Tests with JUnit 5 and RestAssured.
