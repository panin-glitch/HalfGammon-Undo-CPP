# HalfGammon Board Game in C++ | Undo System, Linked List, Dynamic Memory

## Overview

This project is a C++ implementation of a HalfGammon board game with a custom undo system built from scratch. I created it to strengthen my understanding of pointers, dynamic memory, deep copy behavior, and object-oriented design while solving a practical gameplay problem: restoring earlier game states safely and reliably after each move.

Instead of relying on standard library containers for move history, the project uses a custom linked list to store previous board states. That decision turned the project into a hands-on exercise in memory management, state restoration, and debugging pointer-heavy logic in a real application.

## Why This Project Matters

This project demonstrates more than basic game logic. It shows the ability to design a reversible state system, manage heap-allocated data carefully, and recover complex object state without corrupting the current game. For recruiters and hiring managers, it highlights core C++ skills that are directly relevant to systems programming, game logic, and data structure implementation.

## Key Features

- Playable HalfGammon game written in C++
- Custom undo feature that restores previous board states
- Move history stored in a custom linked list
- Deep copy logic to preserve historical game snapshots
- Pointer-based dynamic memory management
- Object-oriented structure for organizing game behavior and board state
- State restoration workflow that supports safer testing and gameplay experimentation

## Tech Stack

- Language: C++
- Core concepts: pointers, classes, dynamic memory allocation, deep copy, linked lists
- Paradigm: object-oriented programming
- Build approach: standard C++ compilation with `g++` or any C++ IDE/compiler toolchain

## How the Undo System Works

The undo feature is the core technical focus of the project. Before each move is finalized, the program captures the current board state and stores it as a new node in a custom linked list. Each node contains a deep-copied snapshot of the game state rather than a shallow reference to existing data.

When the player requests an undo, the program removes the most recent saved state from the linked list and restores the board to that earlier snapshot. This approach prevents pointer aliasing bugs, preserves past states correctly, and makes the game safer to test and extend.

At a high level, the undo flow works like this:

1. The current game state is copied into a new history node.
2. The new node is added to the undo history linked list.
3. The player makes a move and the live board updates.
4. If undo is triggered, the latest saved node is read and the board is restored.
5. The used history node is cleaned up to avoid memory leaks.

## Development Timeline

### Phase 1: Core Game Setup

I started by building the board representation, player flow, and core game rules needed to make HalfGammon playable.

### Phase 2: Object-Oriented Structure

After the base game was working, I organized the program into classes to separate responsibilities such as board state management, gameplay flow, and state updates.

### Phase 3: Undo System Design

The next milestone was designing a custom undo system using a linked list. This required storing previous game states, handling dynamic memory correctly, and deciding when snapshots should be created.

### Phase 4: Restoration and Debugging

The final phase focused on deep copy correctness, restoring board state accurately, and fixing memory and pointer issues that appeared during repeated undo operations.

## Challenges and Fixes

### Challenge: Shallow Copies Corrupted Previous States

Early versions of the undo feature risked reusing references to existing data, which meant older states could change when the live board changed.

**Fix:** I implemented deep copy logic so each history node stores an independent snapshot of the board.

### Challenge: Pointer and Memory Management

Because the undo history is stored with dynamically allocated nodes, incorrect cleanup could lead to leaks or invalid memory access.

**Fix:** I added explicit allocation and cleanup logic for linked list nodes and made sure restored states were handled safely.

### Challenge: Reliable Game State Restoration

Undo is only useful if every relevant part of the game returns to the correct earlier state.

**Fix:** I treated undo as a full state restoration problem, not just a single-move reversal, and verified that the board snapshot logic restored the correct game data consistently.

## How to Run

Once your source files are in `src/`, you can build and run the game from the repository root with a standard C++ compiler.

### Option 1: Build with `g++`

If your entry point is `src/main.cpp`, use:

```bash
g++ -std=c++17 -o halfgammon src/main.cpp
./halfgammon
```

If your project uses multiple source files, compile them together instead:

```bash
g++ -std=c++17 -o halfgammon src/*.cpp
./halfgammon
```

### Option 2: Run in an IDE

You can also open the project in an IDE such as Visual Studio, CLion, or Code::Blocks, build the solution, and run the executable from there.

## Screenshot or GIF Placement

Create an `assets/` folder in the root of the repository and place your media file there.

Recommended file paths:

- `assets/halfgammon-screenshot.png`
- `assets/halfgammon-demo.gif`

Use this Markdown in the README once the file is added:

```md
![HalfGammon gameplay demo](assets/halfgammon-demo.gif)
```

Or, for a screenshot:

```md
![HalfGammon board screenshot](assets/halfgammon-screenshot.png)
```

## Future Improvements

- Add move validation feedback and clearer player prompts
- Expand the game UI beyond a basic console experience
- Add redo support in addition to undo
- Improve automated testing for board restoration cases
- Refactor state history into a more extensible snapshot interface
- Track move descriptions so each undo step is easier to understand

## Summary

This project combines game development with low-level C++ problem solving. The result is a HalfGammon game that not only plays the game, but also demonstrates careful state management through a custom undo system built with linked lists, dynamic memory, and deep copy logic.
