# Cinema Management System (C++)

A console-based **Cinema Management System** written in C++ where cinema staff manage
movies, halls, show schedules, customers and ticket bookings.

Every data structure (**ArrayList, Linked List, Stack, Queue, BST**) is written from
scratch as our own class — **no STL containers** (`vector`, `list`, `stack`, `queue`,
`map`) are used anywhere.

> 📄 Full project design (requirements, member duties, features, build order):
> [docs/Cinema Management System — Project Design (C++).pdf](docs/Cinema%20Management%20System%20%E2%80%94%20Project%20Design%20(C%2B%2B).pdf)

---

## Features

| # | Feature | Data structure | Member |
|---|---------|----------------|--------|
| 1 | Movies — add, update, delete, search, list A–Z, filter by genre | `ArrayList<T>` + `MovieBST` | Member 1 |
| 2 | Halls — add, list | `ArrayList<T>` | Member 1 |
| 3 | Show schedule — add, cancel, reschedule, view (clash detection) | `ShowList` (doubly linked list) | Member 2 |
| 4 | Ticket counter — join line, serve next (FIFO) | `Queue<T>` | Member 3 |
| 5 | Bookings — seat map, book seats, cancel, waitlist | `Queue<T>` + `ArrayList<T>` | Member 3 |
| 6 | Customers — register, search, history, list | `CustomerBST` | Member 4 |
| 7 | Undo last action (book / cancel) | `Stack<T>` | Member 4 |
| 8 | Reports — revenue, popular movie, occupancy, top customer | — | Member 4 |
| 0 | Save and exit (optional bonus, `<fstream>`) | — | Member 4 |

## Architecture

Four layers — each layer only talks to the one directly below it, which is what lets
four people code in parallel:

1. **Interface layer** — `main.cpp` shows menus, reads input, calls `CinemaSystem`.
2. **System layer** — one `CinemaSystem` class owns every manager.
3. **Manager layer** — `MovieManager`, `ScheduleManager`, `BookingManager`, `CustomerManager`.
4. **Data layer** — custom data structures + entity classes (`Movie`, `Hall`, `Show`, `Customer`, `Booking`).

```
main.cpp  →  CinemaSystem  →  one of the 4 managers  →  data structures / entities
```

## Project structure

```
Cinema-Management-System/
├── README.md
├── CONTRIBUTING.md
├── docs/
│   └── Cinema Management System — Project Design (C++).pdf
└── src/
    ├── main.cpp                        (Member 4)
    ├── CinemaSystem.h / .cpp           (Member 4)
    ├── entities/
    │   ├── Movie.h, Hall.h             (Member 1)
    │   ├── Show.h                      (Member 2)
    │   ├── Booking.h                   (Member 3)
    │   └── Customer.h                  (Member 4)
    ├── structures/
    │   ├── ArrayList.h                 (Member 1)
    │   ├── MovieBST.h / .cpp           (Member 1)
    │   ├── ShowList.h / .cpp           (Member 2)
    │   ├── Queue.h                     (Member 3)
    │   ├── CustomerBST.h / .cpp        (Member 4)
    │   └── Stack.h                     (Member 4)
    └── managers/
        ├── MovieManager.h / .cpp       (Member 1)
        ├── ScheduleManager.h / .cpp    (Member 2)
        ├── BookingManager.h / .cpp     (Member 3)
        └── CustomerManager.h / .cpp    (Member 4)
```

## Getting started

### Prerequisites

- A C++ compiler: **g++** (MinGW / MSYS2 on Windows), clang, or MSVC
- **Git**

### Clone the project

Open a terminal (Git Bash / PowerShell / any terminal) and run:

```bash
git clone https://github.com/FaiziNerd/Cinema-Management-System.git
cd Cinema-Management-System
```

Or download it from GitHub: **Code → Download ZIP** (then extract the folder).

### Build

From the project root:

```bash
g++ -std=c++11 -Isrc -o cinema.exe src/main.cpp src/CinemaSystem.cpp \
    src/structures/MovieBST.cpp src/structures/ShowList.cpp src/structures/CustomerBST.cpp \
    src/managers/MovieManager.cpp src/managers/ScheduleManager.cpp \
    src/managers/BookingManager.cpp src/managers/CustomerManager.cpp
```

> Template classes (`ArrayList.h`, `Queue.h`, `Stack.h`) are written fully inside
> their `.h` file — C++ templates cannot be split into `.h` and `.cpp` without
> linker errors.

### Run

```bash
./cinema.exe        # Windows: cinema.exe
```

## Main menu

```
========= CINEMA MANAGEMENT SYSTEM ==========
 1. Movies            (add, update, delete, search, list A–Z)   [M1]
 2. Halls             (add, list)                               [M1]
 3. Show schedule     (add, cancel, reschedule, view)           [M2]
 4. Ticket counter    (join line, serve next, view line)        [M3]
 5. Bookings          (seat map, book, cancel, waitlist)        [M3]
 6. Customers         (register, search, history, list)         [M4]
 7. Undo last action                                            [M4]
 8. Reports                                                     [M4]
 0. Save and exit
=============================================
```

## Rules the whole group follows

- Only `<iostream>`, `<string>` and `<fstream>` (for optional save/load) are included.
  Everything else is ours.
- Every class has a destructor that frees what it owns — no memory leaks.
- `#pragma once` at the top of every header.
- One owner deletes each object; other structures only store the pointer.
- Hardcode 3–4 movies, 2 halls, a few shows and customers at startup so testing
  takes seconds.

## Contributing

Read [CONTRIBUTING.md](CONTRIBUTING.md) for the branching, commit and
**pull request** workflow.

## Team

| Member | Responsibility |
|--------|----------------|
| Member 1 | `ArrayList<T>`, `MovieBST`, `MovieManager` — movies & halls |
| Member 2 | `ShowList`, `ScheduleManager` — show scheduling |
| Member 3 | `Queue<T>`, `BookingManager` — booking & seating |
| Member 4 | `CustomerBST`, `Stack<T>`, `CustomerManager`, `CinemaSystem`, `main.cpp` — customers, undo, reports, integration |
