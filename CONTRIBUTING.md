# Contributing to Cinema Management System

Thanks for contributing! This document explains how to work on the project and
**how to open a pull request (PR)**.

## Ground rules

1. **Never push directly to `main`.** All changes go through a pull request.
2. Each member only edits **their own files** (see the table below), so nobody
   overwrites anyone else's work.
3. Only `<iostream>`, `<string>` and `<fstream>` are allowed as includes.
   No STL containers (`vector`, `list`, `stack`, `queue`, `map`).
4. Template classes (`ArrayList.h`, `Queue.h`, `Stack.h`) must be written fully
   inside their `.h` file.
5. Every header starts with `#pragma once`, and every class has a destructor
   that frees what it owns.

## Who owns which files

| Member | Files |
|--------|-------|
| Member 1 | `src/entities/Movie.h`, `src/entities/Hall.h`, `src/structures/ArrayList.h`, `src/structures/MovieBST.h/.cpp`, `src/managers/MovieManager.h/.cpp` |
| Member 2 | `src/entities/Show.h`, `src/structures/ShowList.h/.cpp`, `src/managers/ScheduleManager.h/.cpp` |
| Member 3 | `src/entities/Booking.h`, `src/structures/Queue.h`, `src/managers/BookingManager.h/.cpp` |
| Member 4 | `src/entities/Customer.h`, `src/structures/CustomerBST.h/.cpp`, `src/structures/Stack.h`, `src/managers/CustomerManager.h/.cpp`, `src/CinemaSystem.h/.cpp`, `src/main.cpp` |

Need to change a file outside your list? Open a PR and mention the file owner
in the description.

---

## How to open a Pull Request

### Step 1 — Fork the repository

1. Open the repo on GitHub: `https://github.com/FaiziNerd/Cinema-Management-System`
2. Click the **Fork** button (top right). This creates a copy under *your* GitHub
   account, e.g. `https://github.com/<your-username>/Cinema-Management-System`.

### Step 2 — Clone YOUR fork

```bash
git clone https://github.com/<your-username>/Cinema-Management-System.git
cd Cinema-Management-System
```

Add the original repo as `upstream` so you can stay up to date:

```bash
git remote add upstream https://github.com/FaiziNerd/Cinema-Management-System.git
```

### Step 3 — Create a branch

Never work on `main`. Create a branch named after your member number and task:

```bash
git checkout main
git pull upstream main            # get the latest changes
git checkout -b m1-arraylist      # example branch name
```

Branch naming convention:

```
m<member-number>-<short-description>
```

Examples: `m1-arraylist`, `m2-showlist-clash`, `m3-booking-flow`, `m4-undo-stack`.

### Step 4 — Do your work

Write or edit your files. Test locally by building (see the README build
command) before committing.

### Step 5 — Commit

```bash
git add src/entities/Movie.h src/structures/MovieBST.cpp src/managers/MovieManager.cpp
git commit -m "M1: add MovieBST insert and inorder traversal"
```

Commit message convention:

```
m<member-number>: <what you did>
```

Examples:

- `m1: implement ArrayList grow and removeAt`
- `m2: insertSorted with clash detection`
- `m3: book seat + print ticket`
- `m4: undo stack pop action`

Keep commits small and focused — one feature per commit.

### Step 6 — Push to your fork

```bash
git push origin m1-arraylist
```

### Step 7 — Open the Pull Request

1. Go to **your fork** on GitHub — you'll see a yellow banner: *"m1-arraylist
   had recent pushes"*. Click **Compare & pull request**.
   (Or: **Pull requests → New pull request → compare `main...your-branch`**.)
2. Set the **base repository** to `FaiziNerd/Cinema-Management-System` and
   **base** branch to `main`. Set **head repository** to your fork and
   **compare** branch to your feature branch.
3. Fill in the PR form:

   **Title:**
   ```
   m1: implement ArrayList grow and removeAt
   ```

   **Description:**
   ```
   ## What changed
   - ArrayList::grow() — doubles capacity, copies elements
   - ArrayList::removeAt() — shifts elements left

   ## How to test
   - Add 11 items into an ArrayList with capacity 10 → array grows
   - removeAt(0) → all items shift, size decreases by 1

   ## Member / files touched
   - Member 1: structures/ArrayList.h
   ```

4. Click **Create pull request**.

### Step 8 — Review and merge

- A teammate (or the member who owns overlapping files) reviews your PR.
- Fix any requested changes by pushing more commits to the same branch —
  the PR updates automatically.
- Once approved, the PR is **merged into `main`** by a reviewer.
- After merging, delete your feature branch:

```bash
git checkout main
git branch -d m1-arraylist
git pull upstream main
```

---

## Keeping your fork updated

Before starting new work, always sync with the main repo:

```bash
git checkout main
git fetch upstream
git merge upstream/main
git push origin main
```

If you already have an open PR, rebase your branch onto the latest `main`:

```bash
git checkout m1-arraylist
git rebase main
git push --force-with-lease origin m1-arraylist
```

## Pull request checklist

Before requesting a review, make sure:

- [ ] The code **compiles** (`g++ ...` with no errors)
- [ ] No STL containers are used — only our own data structures
- [ ] Only `<iostream>`, `<string>`, `<fstream>` are included
- [ ] Headers have `#pragma once`
- [ ] Destructors free everything the class owns (no memory leaks)
- [ ] You only touched your own files (or mentioned the owner if not)
- [ ] Commit messages follow the `m<member>: description` convention
