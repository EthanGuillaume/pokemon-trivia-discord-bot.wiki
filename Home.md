# Welcome to the pokemon-trivia-discord-bot wiki!

## Use Case Diagram
**Actors**
Player - Discord user playing the game
Discord Bot - System managing gameplay
Pokemon Database - Stores Pokemon data
User Database - Stores player statistics

## Features:
* **Feature 1: Core Game Functionality (In Progress)**
* Feature 2: Progressive Hint System
* Feature 3: Leaderboard & Score Tracking
* Feature 4: Difficulty Modes

## Current Storyboard (Feature 1)
**User Story 1 – Casual Fan **
**Feature 1: Core Game Functionality**

**Before (Without Feature):**
Sarah is in a Pokemon Discord server but does not interact
Conversations are too complex (competitive battling)
She feels disconnected and considers leaving
User Goal
Find an easy and fun way to participate in the server

**After (With Feature)**
Flow:
Sarah types !start
Bot displays a Pokemon silhouette
Sarah types !guess Pikachu
Bot responds “Correct!” and shows full image
Sarah earns points and continues playing

Interface & Inputs
Interface: Discord chat
Inputs: !start, !guess
Outputs: Bot messages, images, score updates
**Feedback Loop**
User inputs command -> Bot responds -> User reacts -> Game continues / ends

**Other use cases & storyboards:**
https://github.com/EthanGuillaume/pokemon-trivia-discord-bot/issues


## Relationships
**Mandatory dependencies:**

Start Game requires Retrieve Pokemon Data (must get Pokemon to start)
Submit Guess (when correct) triggers Award Points

**Optional actions:**

Request Hint is optional during Submit Guess
View Leaderboard is optional after Award Points

**Shared behavior:**

Award Points and Retrieve Pokemon Data both interact with databases