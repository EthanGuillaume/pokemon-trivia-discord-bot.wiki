# Welcome to the pokemon-trivia-discord-bot wiki!

The Pokémon Trivia Discord Bot provides members of the community with an engaging, entertaining, and social way to engage with each other. Users will be able to test their own knowledge of Pokémon or challenge their friends by attempting to guess Pokémon from a series of clues that are revealed over time. The bot will maintain a leaderboard to show overall top scorers for every user on the server, to provide a competitive element. The bot will be developed in Python using the discord.py library to manage communication between the bot and the Discord API, as well as to manage processing of user requests. The application logic will be deployed on a cloud-hosted or locally hosted (community) machine, depending on the requirements of the deployment. The bot will store user metrics and Pokémon data in a MySQL database, for persistent storage of this information. User metrics and Pokémon data will be updated and retrieved via structured SQL queries; this will provide very good performance and scalability as additional users join.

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
**User Story 1 – Casual Fan**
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

**Challenges**
Some of the challenges we faced when getting this MVP was the intial bot and discord setup as this just required really getting keys and profiles working. Another challenging aspect was finding where to pull images for Pokemon. Originally, we wanted to pull this from a database, however, for now we are pulling from a website. We might keep it this way, or create a database and populate it with what this website holds.


**Implementation Summary:**
Our bot.py file has our logic for setting up our discord bot and following the format rules that discord requires to setup functions for our first feature.

**What's Next?**
Working on feature 2 and 3 before our next sprint meeting where we implement leaderboards and difficulty levels.

<img width="617" height="734" alt="image" src="https://github.com/user-attachments/assets/e3215148-b15c-48f6-af1d-94c61d53bcba" />

