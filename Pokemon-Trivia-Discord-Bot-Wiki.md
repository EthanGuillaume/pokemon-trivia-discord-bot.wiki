# Welcome to the pokemon-trivia-discord-bot wiki!

The Pokémon Trivia Discord Bot provides members of the community with an engaging, entertaining, and social way to engage with each other. Users will be able to test their own knowledge of Pokémon or challenge their friends by attempting to guess Pokémon from a series of clues that are revealed over time. The bot will maintain a leaderboard to show overall top scorers for every user on the server, to provide a competitive element. The bot will be developed in Python using the discord.py library to manage communication between the bot and the Discord API, as well as to manage processing of user requests. The application logic will be deployed on a cloud-hosted or locally hosted (community) machine, depending on the requirements of the deployment. The bot will store user metrics and Pokémon data in a MySQL database, for persistent storage of this information. User metrics and Pokémon data will be updated and retrieved via structured SQL queries; this will provide very good performance and scalability as additional users join.

## Use Case Diagram
**Actors**
Player - Discord user playing the game
Discord Bot - System managing gameplay
Pokemon Database - Stores Pokemon data
User Database - Stores player statistics

## Architecture
**User Layer: Discord commands / UI**
* Interface where users can type commands. !start, !guess, !end, !help, etc.
* Receives user input and sends info back - knows nothing about data fetch / storage.

**Application Layer: Logic**
* Includes GameState class (answer, guesses, hint_index, difficulty, etc…)
* Builds hints and calculates scores.
* Essential core logic to how the game actually operates.

**Data Layer: User persistence**
* LeaderboardRepository class to store user scores inside a server-wide leaderboard.
* PokemonRepository fetches PokeAPI data as a source for the other layers to use.


## Features:
* Feature 1: Core Game Functionality (Completed)
* Feature 2: Progressive Hint System (Completed)
* Feature 3: Leaderboard & Score Tracking (Completed)
* Feature 4: Difficulty Modes (Completed)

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

ORIGINAL DIAGRAM:
<img width="617" height="734" alt="image" src="https://github.com/user-attachments/assets/e3215148-b15c-48f6-af1d-94c61d53bcba" />


***


## Change log [5 points]

**Feature 1 (changed 4/28):**
* After creating a detailed diagram for feature 1, I decided to implement the classes that best fit our code. Originally we did not really have class, just standalone functions. 
* Added GameState class to store active game session data, replacing the plain dictionary
* Added HintService class to own build_hints() and pretty_text(), moving hint logic out of the command handlers
* Added PokemonRepository class to own all API calls and silhouette image building moving them out of !start
* Added LeaderboardRepository class to own all SQLite logic, moving it out of the bot commands
* Removed all loose standalone functions so that they are replaced by class methods
* Bot commands now only handle Discord UI - business logic and database access live in dedicated classes, applying Single Responsibility Principle and Separation of Concerns across UI, application, and persistence layers as the instructions wanted.

**Feature 2 (n/a):**
* No refactor needed for feature 2, relied on the same classes we refactored in feature 1.
* Functionality is the exact same as listed in our wiki.

**Feature 3 (changed 4/29):**
* We originally wanted win rate percentage, number of games played, and show placement of users outside of top 10, but we decided to get rid of these to keep complexity a little lower.
* Instead we just show the top 10 leaderboards of everyone on the server. If you are not in the top 10, you don’t show up in the leaderboard.
* Again, after we created the detailed class diagram for our feature 3 based on what we wanted we added even more classes, similar to feature 1.
* Added LeaderboardEntry class to wrap raw database rows into a good object
* Added LeaderboardService class with format_leaderboard()
* Updated LeaderboardRepository.get_top_scores() to return a list of LeaderboardEntry objects instead of raw tuples
* Refactored the !leaderboard command to call leaderboard_service.format_leaderboard() instead of building the embed inline, again supports separation of concerns and single responsibility principles.
* We also changed high_score to total_score in our code because we accidentally made it score the personal best which was something that we forgot to communicate to each other so that was one small change.

**Feature 4 (changed 4/27 & 4/29):**
* Changed specs and how this is implemented. Originally wanted hard difficulty to be legendary pokemon only, but for complexity sake, we made it include every generation of pokemon. So we changed how each difficulty actually works to fit well with the pokemon api we are using. Also changed point scoring such that hard difficulty can award up to 200 points and easy can give 100. 
* Added DifficultyService class with DIFFICULTY_RANGES and DIFFICULTY_BASE_SCORES as class attributes and calculate_score as a method within
* Removed standalone calculate_score function
* Updated !start command to reference DifficultyService.DIFFICULTY_RANGES instead of the standalone dictionary. The class now stores everything difficulty related.
* Updated !guess command to call difficulty_service.calculate_score()





## Technology used [5 points]

**Python:** Python is primary coding language utilized for creating both our game and its bot functionality.
**Discord:** Discord.py and Discord API were both utilized in order to create the bot command functions as well as allow users to interactively play the game via the Discord chat interface.
**Mermaid (UML diagrams):** Mermaid was used in the creation of both our class diagram and sequence diagrams.
**GitHub:** GitHub was used to maintain versions, track issues and have a common location for all team members to share project documentation.
**SQLite (local database):** The data used for saving and retrieving player scores to be displayed on the leaderboard was created using an SQLite database.
**pokeapi.co (Pokemon API for characteristics):** The data used to display the Pokemon and create hints were obtained via the PokeAPI.
**PIllow (PIL - image processing):** Pillow (PIL) was used to convert the Pokémon images to silhouettes prior to displaying them in the game and on the leaderboard.



## Contributions and Design Decisions [50 points]
* Work was distributed by feature so that each active team member contributed to both the design and implementation of the system. For development purposes, each feature includes contribution percentages to show how work was divided when multiple team members collaborated on the same component.
* The way these diagrams are ordered is 4 per feature. Which equates to about 4 per active group member.
* 1-4 features are listed here, with contributions from each member (percentage) and 4 diagrams per feature -  conceptual class diagram, detailed class diagram, 2 sequence diagrams.

**Feature 1: Contributions (Ethan Guillaume: 80%, Daniel Lee 20%)**
* Setup discord bot / API. Implemented first MVP with start, guess, and end commands with silhouette based image guessing using the Poke API. Got baseline framework creating async bot calls in python.
* Daniel adapted and improved upon start and guess commands to be fully functional and compatible with all pokemon in the database. 

Feature 1: Diagram 1 - Conceptual Class Diagram

<img width="487" height="638" alt="image15" src="https://github.com/user-attachments/assets/508335d4-691c-40bc-bd7e-9444124dd4b3" />

Feature 1: Diagram 2 - Detailed Class Diagram
<img width="647" height="519" alt="image8" src="https://github.com/user-attachments/assets/58c779e3-e0e9-4961-9557-a193c1357e88" />

Feature 1: Diagram 3 - Sequence Diagram 1 - Start game and guess correctly
<img width="724" height="554" alt="image1" src="https://github.com/user-attachments/assets/4db228d9-7792-458c-ba62-4d977049d9c0" />

Feature 1: Diagram 4 - Sequence Diagram 2 - Start game, guess incorrectly, end game.
<img width="610" height="554" alt="image9" src="https://github.com/user-attachments/assets/ad98a830-966d-4228-aa84-e9b1b5a0f09e" />

From our testing, the code matches the diagrams in terms of the flow / architecture. The only refactor we had to do was based on the original class diagrams where we just had to implement the classes, otherwise our logic did not really change, just organizing these into different layers is what changed.

**Feature 2: Contributions (Ethan Guillaume: 80%, Ali Hussainy: 20%)**
* Implemented progressive hint system with 5 hints. !hint will start to pull one of 5 characteristics from PokeAPI regarding each specific pokemon. Will start with color then move its way over to the number of letters in pokemon.
* Ali reviewed Feature 2 diagrams in comparison to the implementation, and provided assistance on the improvement of the feature documentation. He also verified that the hint flow conformed to the layered architecture, and approved the final diagrams for this feature.

Feature 2: Diagram 1 - Conceptual Class Diagram

<img width="268" height="638" alt="image2" src="https://github.com/user-attachments/assets/fe74b205-0e70-4285-8f5a-a5a2cd65d280" />

Feature 2: Diagram 2 - Detailed Class Diagram
<img width="653" height="620" alt="image11" src="https://github.com/user-attachments/assets/b131c36d-4bc6-4f2c-95ce-035e895c353f" />

Feature 2: Diagram 3 - Sequence Diagram 1 - Start game with 1 hint and guess correctly
<img width="612" height="569" alt="image3" src="https://github.com/user-attachments/assets/4032c305-7d2d-473c-b8d0-53df5d1a373e" />

Feature 2: Diagram 4 - Sequence Diagram 2 - Start game with all hints and guess incorrectly, end game
<img width="612" height="763" alt="image10" src="https://github.com/user-attachments/assets/63a126c4-153e-4797-be8f-af359b50c397" />


**Feature 3: Contributions (Ethan Guillaume: 5%, Ayden Nguyen 40%, Alyssa Nguyen 55%)**
* Ayden created placeholders for the leaderboard and set up the SQLite database. He also created a function to calculate their score
* Alyssa implemented the leaderboard to display the username and points earned
* Ethan helped with bug fixing and testing

Feature 3: Diagram 1 - Conceptual Class Diagram

<img width="268" height="638" alt="image5" src="https://github.com/user-attachments/assets/4d8c0653-a0a4-4217-be59-207c59415057" />

Feature 3: Diagram 2 - Detailed Class Diagram
<img width="943" height="583" alt="image14" src="https://github.com/user-attachments/assets/7f9b625a-6c64-4101-a8ba-3fedd56f1fef" />

Feature 3: Diagram 3 - Sequence Diagram 1 - Start game, guess correctly, check leaderboard (in top 10)
<img width="797" height="792" alt="image12" src="https://github.com/user-attachments/assets/d4298ac5-e328-4032-a696-454fd6d5ec4d" />

*Switched from personal best to total score

Feature 3: Diagram 4 - Sequence Diagram 2 - Check leaderboard (not in top 10)
<img width="754" height="373" alt="image13" src="https://github.com/user-attachments/assets/1079e0a3-b3f4-4fe1-b7cb-dde69c3cae39" />


**Feature 4: Contributions (Ethan Guillaume 60%, Adyen Nguyen 40%)**
* Ayden set up a framework for the score system, Ethan made small tweaks to it per difficulty.
* Ethan added difficulty system for easy normal hard, where each difficulty is based on number of pokemon from API. Easy = Gen I, Medium = I-III, Hard = all of them.

Feature 4: Diagram 1 - Conceptual Class Diagram

<img width="268" height="638" alt="image16" src="https://github.com/user-attachments/assets/840ba1a5-9ecf-48fe-b51e-f01ae7214d93" />


Feature 4: Diagram 2 - Detailed Class Diagram
<img width="851" height="410" alt="image4" src="https://github.com/user-attachments/assets/a6a6abae-d16b-43f7-a590-53f32b7263a2" />


Feature 4: Diagram 3 - Sequence Diagram 1 - Start game on medium difficulty, guess correctly.
<img width="1999" height="1433" alt="image7" src="https://github.com/user-attachments/assets/50d785c0-0ab0-4f53-a3ac-e7d811863ba2" />

* Replaced personal best with total score

Feature 4: Diagram 4 - Sequence Diagram 2 - Start on hard difficulty, guess incorrectly, end game.
<img width="759" height="638" alt="image6" src="https://github.com/user-attachments/assets/18888a8b-2035-4227-aa79-0c3dd929d06e" />


## Diagram Verification and Approval by Ali Hussainy:

**Feature 1**: Approved by Ali Hussainy. I can validate that the diagrams accurately represent how the game begins, along with how the game flow of guessing, acquiring the Pokémon, generating silhouettes, and handling scores work.

**Feature 2:** Approved by Ali Hussainy. I can validate that the diagrams accurately portray how the hint system works and how the hints are processed, as well as the interactions of the bot with the hint service, repository, and game state.

**Feature 3:** Approved by Ali Hussainy. I can validate that the diagrams accurately represent how the leaderboard system works, how the top scores are stored in a database, along with their displayed format.

**Feature 4:** Approved by Ali Hussainy. I can validate that the diagrams accurately represent how the difficulty system works, how scores are calculated according to different levels of difficulty, and how Pokémon are filtered by a level of difficulty.


***

## Software Reuse [10 points]

https://www.youtube.com/watch?v=YD_N6Ffoojw
* Used this video to understand how to setup Discord bot and bot commands coding structure. This was the ultimate framework for how we setup all of our code. All functions are async in order to follow the correct structure that the bot needs. It must follow this structure or else it doesn’t work.

https://pillow.readthedocs.io/en/stable/
* Used the Pillow (PIL) package in python to configure the image from PokeAPI to make it into a silhouette in Discord.

https://docs.python.org/3/library/sqlite3.html
* SQLite documentation used for our database setup / implementation.

https://www.uml-diagrams.org/class-diagrams-overview.html
* UML documentation website with examples on how to create class diagrams and we also used it to create the sequence diagrams.

These above sources were learned. Our group decided not to reuse code from other groups.
These sources alone were very useful as they helped set up the baseline of our entire app and we would not have been able to integrate without them.


## In-Class Demo [30 points]

Our Team will show the current MVP of The Pokémon Trivia Discord Bot in class and show examples of the main functionality we have built. The audience will see how to start a game, guess at The Pokémon Trivia Discord Bot, use the hint feature, view their position on the leaderboard, and change difficulty levels during the gameplay. Additionally, we will be presenting how we met our requirements, explained with design diagrams, what technologies were used, the status of our implementation, and challenges faced with restructuring the project and organizing it as a layered architecture.
