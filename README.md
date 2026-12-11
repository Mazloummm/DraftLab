# DraftLab
# Deadlock DraftLab

A Java-based team composition analysis and draft simulation tool inspired by Valve's multiplayer MOBA, Deadlock.

Deadlock DraftLab evaluates hero matchups, team compositions, lane synergies, role distribution, and damage balance to determine which team has the stronger draft through a rule-based scoring system.

![Java](https://img.shields.io/badge/Language-Java-orange)
![OOP](https://img.shields.io/badge/Architecture-OOP-blue)
![Interface](https://img.shields.io/badge/Interface-CLI-green)
![Status](https://img.shields.io/badge/Status-In%20Development-yellow)

---

## Project Overview

Drafting is an important strategic component of competitive multiplayer games. Individual hero strength does not necessarily determine the effectiveness of an entire team.

Deadlock DraftLab addresses this problem by evaluating multiple strategic factors simultaneously, providing users with a structured analysis of team strengths, weaknesses, and potential matchup advantages.

The application simulates matches between two opposing teams:

- **Archmother**
- **Hidden King**

Each team consists of six unique heroes distributed across three 2v2 lanes.

## Features

- Random 6v6 draft generation
- Hero database with 15 implemented heroes
- Individual hero information and search functionality
- Hard and soft counter detection
- Lane synergy evaluation
- Three-lane matchup simulation
- Team role distribution analysis
- Weapon and spirit damage balance analysis
- Rule-based match outcome prediction
- Interactive console menu
- Persistent match history
- Input validation and custom exception handling

## Hero Classification

Each hero is represented as an object containing five attributes:

| Attribute | Description |
|---|---|
| Name | Unique hero name |
| Role | Primary team responsibility |
| Difficulty | Difficulty rating from 1 to 5 |
| Playstyle | Hero's combat behavior |
| Damage Type | Primary damage classification |

### Roles

- Frontline
- Carry
- Support
- Control

### Damage Types

- Weapon
- Spirit
- Hybrid

### Playstyles

- Bruiser
- Initiator
- Assassin
- Marksman
- Mage
- Sniper
- Skirmisher
- Zoner
- Disruptor
- Enabler
- Roamer

## Draft Analysis System

The simulation evaluates each draft through three main components.

### 1. Lane Matchups

Each team is divided into three lanes:

| Lane | Archmother | Hidden King |
|---|---|---|
| Left | Heroes 1–2 | Heroes 1–2 |
| Middle | Heroes 3–4 | Heroes 3–4 |
| Right | Heroes 5–6 | Heroes 5–6 |

Each hero is evaluated against both opposing heroes in their assigned lane.

### 2. Counters and Synergies

The application uses predefined strategic relationships between hero playstyles.

| Interaction | Score |
|---|---:|
| Hard Counter | +6 |
| Soft Counter | +3 |
| Positive Lane Synergy | +4 |
| Neutral Interaction | 0 |

Examples of hard counters include assassins against snipers and disruptors against assassins.

Examples of positive synergies include initiators paired with mages and enablers paired with marksmen.

### 3. Team Composition

The team analyzer evaluates the overall structure of each team.

Factors include:

- Frontline availability
- Carry distribution
- Support availability
- Crowd control
- Overall role diversity
- Weapon and spirit damage distribution

Balanced compositions receive bonuses, while strategically unbalanced compositions receive penalties.

## Scoring System

Each team begins with a base score of 100.

**Final Score = Base Score + Role Balance + Damage Balance + Lane Score**

The team with the higher final score is predicted to have the stronger draft.

If both teams receive identical scores, the match is classified as even.

These scores represent heuristic draft evaluations rather than statistically calibrated win probabilities.

## Object-Oriented Architecture

Deadlock DraftLab is designed around object-oriented programming principles to improve modularity, maintainability, and extensibility.

### Encapsulation

Class attributes are private and accessed through controlled public methods. Constructor validation and defensive copies protect internal object state.

### Inheritance

HardCounterRule and SoftCounterRule inherit shared scoring behavior from the abstract CounterRule class.

### Polymorphism

Different matchup rules are evaluated through the MatchupRule interface, allowing the simulator to process multiple rule implementations uniformly.

### Abstraction

Interfaces and abstract classes separate matchup evaluation behavior from specific counter implementations.

### Composition and Aggregation

Teams contain collections of Hero objects, while Lane objects reference participating heroes and contain matchup rules.

### Design Pattern

The Strategy design pattern is used to represent interchangeable matchup evaluation rules.

The architecture allows additional counter rules to be introduced without significantly modifying the existing simulation system.

## Project Structure

| File | Responsibility |
|---|---|
| Main.java | Application entry point and initialization |
| Hero.java | Hero attributes and information |
| HeroDatabase.java | Hero storage and search operations |
| Team.java | Team composition and validation |
| Lane.java | Lane matchup and synergy analysis |
| MatchSimulator.java | Draft generation and lane simulation |
| TeamAnalyzer.java | Team balance and final scoring |
| MatchupRule.java | Matchup evaluation interface |
| CounterRule.java | Abstract counter rule implementation |
| HardCounterRule.java | Hard counter evaluation |
| SoftCounterRule.java | Soft counter evaluation |
| InvalidDraftException.java | Custom draft exception |
| DraftMenu.java | Console interface and user interaction |
| MatchHistory.java | Persistent match result storage |
| Role.java | Hero role enumeration |
| Playstyle.java | Hero playstyle enumeration |
| DamageType.java | Damage type enumeration |

## Technologies Used

- Java
- Java Collections Framework
- ArrayList
- Java File I/O
- Exception Handling
- Object-Oriented Programming
- Strategy Design Pattern
- Visual Studio Code
- Git and GitHub

## Installation and Usage

### Prerequisites

- Java Development Kit (JDK 8 or newer)
- A terminal or Java-compatible IDE

### Installation

Clone or download the repository and open the project directory.

Compile the Java source files:

`javac -d out src/*.java`

Run the application:

`java -cp out Main`

Alternatively, open the project in Visual Studio Code with the Java Extension Pack installed and run Main.java.

## Console Interface

    ==============================
           DEADLOCK DRAFTLAB
    ==============================

    1. Generate Random Draft
    3. Display All Heroes
    4. Search Hero
    5. View Match History
    0. Exit

    Enter your choice:

## Example Match Result

    ===== TOTAL LANING SCORES =====

    Archmother: 13
    Hidden King: 4

    Overall Laning Advantage: Archmother

    ===== FINAL MATCH RESULT =====

    Archmother: 118
    Hidden King: 144

    Predicted Winner: Hidden King

This example demonstrates how a team with weaker lane matchups may still receive a higher overall score due to superior team composition.

## Data Persistence

Match results are automatically stored in a local file named `match_history.txt`.

Stored information includes:

- Match date and time
- Archmother team composition
- Hidden King team composition
- Final team scores
- Predicted winner

Previous match results remain accessible after restarting the application.

## Error Handling

The application handles invalid operations through standard Java exceptions and the custom InvalidDraftException class.

Validation includes:

- Invalid menu inputs
- Insufficient heroes
- Incomplete team compositions
- Duplicate hero selections within a team
- Invalid hero attributes
- Team capacity violations
- File reading and writing errors

## Current Limitations

- Hero classifications are manually defined.
- Match predictions are based on predefined scoring rules rather than actual competitive match statistics.
- Player skill, item builds, map control, and individual execution are not currently considered.
- The hero database contains a limited selection of heroes.
- The application currently uses a console-based interface.

## Future Improvements

- Manual hero drafting
- Expanded hero database
- Hero-specific counter relationships
- Configurable scoring weights
- Automated JUnit testing
- Organized Java package structure
- Graphical user interface
- Statistical analysis using real match data
- Advanced team composition recommendations

## Project Objectives

Deadlock DraftLab demonstrates the practical application of software engineering and object-oriented programming concepts through a game-oriented analytical tool.

The project emphasizes modular architecture, reusable components, strategic evaluation, data persistence, and maintainable Java development.

## Author

**Amr Ibrahim**
**Amr Nasr**

## Disclaimer

Deadlock DraftLab is an independent educational project and is not affiliated with, endorsed by, or sponsored by Valve Corporation.

Deadlock and its associated characters are the property of their respective owners.
