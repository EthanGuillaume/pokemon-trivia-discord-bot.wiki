Welcome to the pokemon-trivia-discord-bot wiki!

Use Case Diagram
Actors
Player - Discord user playing the game
Discord Bot - System managing gameplay
Pokemon Database - Stores Pokemon data
User Database - Stores player statistics
Use Cases
UC1: Start Game
Player types !start. Bot retrieves random Pokemon from database and displays silhouette.

UC2: Submit Guess
Player types !guess [name]. Bot validates answer and provides feedback.

UC3: Request Hint
Player types !hint. Bot retrieves Pokemon characteristics and displays next hint (name length → color → type → generation).

UC4: View Leaderboard
Player types !leaderboard. Bot queries User Database and displays top 10 players plus requesting player's rank.

UC5: Award Points
Bot calculates points based on hints used and updates player's score in User Database.

UC6: Retrieve Pokemon Data
Bot queries Pokemon Database for Pokemon information needed during gameplay.

Relationships
Mandatory dependencies:

Start Game requires Retrieve Pokemon Data (must get Pokemon to start)
Submit Guess (when correct) triggers Award Points
Optional actions:

Request Hint is optional during Submit Guess
View Leaderboard is optional after Award Points
Shared behavior:

Award Points and Retrieve Pokemon Data both interact with databases