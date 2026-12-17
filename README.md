# IT-140 | Introduction to Scripting

## Python Text-Based Adventure Game

**Project:** Lucky Charms Adventure Game  
**Author:** Mathew Dawson  
**Institution:** Southern New Hampshire University (SNHU)  
**Course:** IT-140 — Introduction to Scripting  
**Language:** Python 3

## Project Overview

This repository contains a Python-based, command-line adventure
game originally developed as an academic project during my
Bachelor of Science in Computer Science program at Southern
New Hampshire University.

The application demonstrates foundational programming concepts,
including data structures, conditional logic, control flow,
user input processing, inventory management, and game-state
management.

The original academic source code is preserved as a record
of my programming experience and technical development.

## Game Objective

The player navigates nine interconnected rooms while collecting
seven unique items. The objective is to collect all seven items
before entering the Lounge and encountering Count Chocula.

Entering the villain's room before collecting the required
items results in defeat.

## Technical Competencies

| Area | Concepts Demonstrated |
| --- | --- |
| Programming | Python 3 |
| Data Structures | Nested dictionaries and lists |
| Control Flow | While loops and for loops |
| Conditional Logic | If, elif, and else statements |
| Input Processing | String manipulation and command parsing |
| Input Validation | Movement and item collection checks |
| State Management | Player location, inventory, and game status |
| Algorithmic Thinking | Room navigation and victory conditions |
| Technical Documentation | Inline source code comments |

## Application Requirements

- Python 3
- Command Prompt, PowerShell, Terminal, or another compatible
  command-line environment
- No external Python packages required

## Getting Started

### 1. Clone the Repository

```bash
git clone https://github.com/matdawson/IT140-ProjectTwo.git
cd IT140-ProjectTwo
```

### 2. Run the Application

On Windows:

```powershell
python TextBasedGame.py
```

On macOS or Linux:

```bash
python3 TextBasedGame.py
```

## Gameplay Instructions

| Command | Action |
| --- | --- |
| go north | Move north |
| go south | Move south |
| go east | Move east |
| go west | Move west |
| get item_name | Collect an available item |
| exit | Exit the game |

Commands are case-insensitive.

### Collectible Items

- Rainbow
- Moon
- Star
- Clover
- Horseshoe
- Hourglass
- Heart

### Game Locations

| Room | Item or Purpose |
| --- | --- |
| Great Hall | Starting location |
| Bedroom | Rainbow |
| Dining Room | Moon |
| Cellar | Star |
| Den | Clover |
| Kitchen | Horseshoe |
| Gallery | Hourglass |
| Dungeon | Heart |
| Lounge | Villain encounter |

## Example Gameplay

```text
You are in the Great Hall
Inventory: []
Enter your move:
> go north

You are in the Gallery
Inventory: []
You found a HOURGLASS
Enter your move:
> get hourglass
```

## Original Implementation and Known Limitations

The original academic implementation supports room navigation,
item collection, inventory tracking, and intended victory
and defeat conditions.

A subsequent source code review identified opportunities
to improve the application's reliability and maintainability.

Known limitations include:

- Duplicate item collection.
- Incomplete movement command validation.
- Incorrect handling of certain invalid directions.
- Potential unhandled navigation exceptions.
- Victory conditions based on inventory length rather than
  unique required items.
- Incomplete handling of unexpected input termination.
- Limited modularity and no automated test suite.

These limitations are documented to support future
troubleshooting, regression testing, and modernization.

## Modernization Roadmap

A separate modernized implementation is planned to demonstrate
continued technical development while preserving the original
academic source code.

Planned improvements include:

- Preventing duplicate inventory items.
- Strengthening command and direction validation.
- Correcting victory and defeat conditions.
- Implementing graceful exception handling.
- Refactoring game logic into reusable functions.
- Adopting PEP 8 naming conventions.
- Adding Python type hints and docstrings.
- Developing automated functional and regression tests.
- Documenting identified defects and their resolutions.

Modernization Status: Planned — not yet implemented.

## Professional Development

This project demonstrates foundational programming and logical
problem-solving skills developed during my computer science
education.

The planned modernization will provide an opportunity to
demonstrate additional competencies relevant to IT support
and technical operations, including:

- Systematic troubleshooting
- Defect reproduction
- Root cause analysis
- Technical documentation
- Functional and regression testing
- Version control
- Software maintainability

## Repository Contents

| File | Description |
| --- | --- |
| [TextBasedGame.py](TextBasedGame.py) | Original academic Python source code |
| README.md | Project overview and technical documentation |

## Project Disclaimer

This is an unofficial, noncommercial academic project created
for educational purposes.

Lucky Charms and Count Chocula are third-party brands and
characters belonging to their respective rights holders.
This project is not affiliated with, sponsored by, or endorsed
by General Mills.

## Connect With Me

- [GitHub Profile](https://github.com/matdawson)
- [LinkedIn Profile](https://www.linkedin.com/in/mathewdawson/)

---

*Academic portfolio project demonstrating programming
fundamentals, logical problem-solving, and a commitment
to continuous technical improvement.*
