# TU Graz Projects

Overview of the programming projects from my Software Engineering and Management studies at TU Graz.

**The source code of these projects is intentionally not published here.** The courses ask students not to share their solutions, and the assignment texts and tests belong to the university. I am happy to walk through the code in an interview or give access on request.

For projects that are fully my own, see my other repositories: `vinted-monitoring-bot` and `claude-multi-agent-web-hub`.

## Game Bot "90grad" (C++, team of three, Algorithms and Games, since Oct 2026)

A bot for a two-player board game that plays online against the bots of other teams.

- Our team ranks #3 on the course's Elo leaderboard (as of 30 Nov 2026): 958 wins, 6 defeats, no draws, 1,020 matches.
- My part: the move generation, the first evaluation function and the negamax search with alpha-beta pruning and move ordering. I checked that it returns the same results as plain negamax.
- Tech: C++.

## Chess++ (C++20, team of three, OOP1)

A chess variant with modified rules and special piece powers, driven by config files and terminal commands.

- Object-oriented design: piece hierarchy with inheritance and virtual functions, a custom exception hierarchy with exit codes, command handling, game state and main loop.
- Our team was the first to pass all test cases.
- Afterwards we built a chess AI with alpha-beta pruning and a time-limited depth search.
- Tech: C++20, clang++, Make.

## Only One Prevailing (C++, individual, OOP1)

A card game for 2 to 5 players with action cards and ration management.

- Classes, inheritance, virtual functions, constructors and destructors, strings and file streams, `std::vector`.
- Tech: C++20, Make.

## Notebooks REST API (Java, OOP2)

A REST API for notebooks and their entries with request validation and structured error responses through a global exception handler.

- Tech: Java, Spring Boot 4.1, Jackson, Hibernate, PostgreSQL driver, Maven. Tests with JUnit 5 and RestAssured.
