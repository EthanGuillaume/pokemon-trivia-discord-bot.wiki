Welcome to the pokemon-trivia-discord-bot wiki!

# Use Case Diagram

## Actors
1. **Player** - Discord user playing the trivia game
2. **Discord Bot** - Automated system managing gameplay
3. **Pokemon Database** - Storage of Pokemon data

## Use Cases

### UC1: Start Game
**Actor:** Player  
**Description:** Player initiates a new trivia game by typing !start command. System retrieves random Pokemon from database and displays silhouette.  
**Preconditions:** Player is in Discord server with bot  
**Postconditions:** Game state created, silhouette displayed  

### UC2: Submit Guess
**Actor:** Player  
**Description:** Player submits a Pokemon name guess using !guess command. System validates the guess against the correct answer.  
**Preconditions:** Active game exists in channel  
**Postconditions:** Feedback provided, points awarded if correct  

### UC3: Request Hint
**Actor:** Player  
**Description:** Player requests a hint during active game. System provides progressive hint (name length, type, color, generation).  
**Preconditions:** Active game exists  
**Postconditions:** Hint displayed, score penalty applied  

### UC4: View Leaderboard
**Actor:** Player  
**Description:** Player checks rankings by typing !leaderboard. System queries database and displays top 10 players plus user's rank.  
**Preconditions:** At least one completed game  
**Postconditions:** Leaderboard displayed  

### UC5: Retrieve Pokemon Data
**Actor:** Discord Bot  
**Description:** Bot queries Pokemon database for random selection or specific Pokemon characteristics.  
**Preconditions:** Database connection established  
**Postconditions:** Pokemon data returned  

### UC6: Award Points
**Actor:** Discord Bot  
**Description:** Bot calculates and awards points based on correct guess and hints used.  
**Preconditions:** Player guessed correctly  
**Postconditions:** Score updated in database  

## Relationships

### Includes
- **Start Game** includes **Retrieve Pokemon Data** (must get Pokemon to start game)
- **Submit Guess** includes **Award Points** (correct guess triggers point award)

### Extends
- **Request Hint** extends **Submit Guess** (optional action during gameplay)
- **View Leaderboard** extends **Award Points** (player may check rankings after earning points)

### Generalization
- **Award Points** and **View Leaderboard** are specializations of "Database Operations" (both interact with user data storage)
