Welcome to the pokemon-trivia-discord-bot wiki!

Use Case Diagram
Actors
Player - Discord user playing the game
Discord Bot - System managing gameplay
Pokemon Database - Stores Pokemon data
User Database - Stores player statistics

Use Cases:
UC1: Submit Guess
Player types !start to retrieve random silhouette and !guess [name]. Bot validates answer and provides feedback.

UC2: Request Hint
Player types !hint. Bot retrieves Pokemon characteristics and displays next hint (name length → color → type → generation).

UC3: View Leaderboard
Player types !leaderboard. Bot queries User Database and displays top 10 players plus requesting player's rank.

UC4: Difficulty Modes
Users choose difficulty when starting games.



Relationships
Mandatory dependencies:

Start Game requires Retrieve Pokemon Data (must get Pokemon to start)
Submit Guess (when correct) triggers Award Points
Optional actions:

Request Hint is optional during Submit Guess
View Leaderboard is optional after Award Points
Shared behavior:

Award Points and Retrieve Pokemon Data both interact with databases