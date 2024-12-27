# Chess Game Implementation

## Overview

The chess game implementation manages the complete state of a chess game, including move history, variations, game outcomes, and PGN/FEN support. The implementation allows for complex game trees with variations and provides mechanisms for game state traversal.

## Core Components

### Game Structure

The `Game` struct is the central component that maintains the game state:

```go
type Game struct {
    pos                  *Position // Current position
    outcome              Outcome   // Game result
    tagPairs            TagPairs   // PGN tag pairs
    rootMove            *Move      // Root of move tree
    currentMove         *Move      // Current position in tree
    comments            [][]string // Game comments
    method              Method     // How the game ended
    ignoreAutomaticDraws bool      // Flag for automatic draw handling
}
```

### Game Outcomes

Games can end with the following outcomes:
- `NoOutcome`: Game in progress
- `WhiteWon`: White victory
- `BlackWon`: Black victory
- `Draw`: Draw agreed

### End Methods

The game can end through various methods:
- `Checkmate`: Victory by checkmate
- `Resignation`: Player resigns
- `DrawOffer`: Draw by agreement
- `Stalemate`: Draw by stalemate
- `ThreefoldRepetition`: Draw by position repetition
- `FivefoldRepetition`: Automatic draw
- `FiftyMoveRule`: Draw by fifty move rule
- `SeventyFiveMoveRule`: Automatic draw
- `InsufficientMaterial`: Draw by insufficient material

## Game Management

### Creation

Create new games using the `NewGame` function:

```go
// Default starting position
game := NewGame()

// From FEN string
game := NewGame(FEN("rnbqkbnr/pppppppp/8/8/8/8/PPPPPPPP/RNBQKBNR w KQkq - 0 1"))

// From PGN reader
game := NewGame(PGN(reader))
```

### Move Management

The game supports a tree structure of moves with variations:

```go
// Add a move
game.PushMove("e4", &PushMoveOptions{ForceMainline: true})

// Navigate moves
game.GoForward()  // Move forward in current line
game.GoBack()     // Move back one move
game.NavigateToMainLine() // Return to main line
```

### Position Analysis

```go
// Get current position
pos := game.Position()

// Get valid moves
moves := game.ValidMoves()

// Check game status
if game.Outcome() == NoOutcome {
    // Game still in progress
}
```

### Variations and Move Tree

The game maintains a tree structure for moves and variations:

```go
// Get main line moves
moves := game.Moves()

// Get variations at current position
variations := game.Variations(currentMove)

// Add variation
game.AddVariation(parentMove, newMove)
```

## Game State Tracking

### Position Tracking

The game tracks positions for:
- Current game state
- Move history
- Position repetition
- Draw detection

### Draw Detection

Automatic draws are detected for:
- Fivefold repetition
- Seventy-five move rule
- Insufficient material

Manual draws can be claimed for:
- Threefold repetition
- Fifty move rule
- Draw offer

```go
// Check eligible draws
draws := game.EligibleDraws()

// Claim draw
game.Draw(ThreefoldRepetition)
```

### Game End Handling

```go
// Resignation
game.Resign(White)

// Check outcome
if game.Outcome() != NoOutcome {
    method := game.Method()
    // Handle game end
}
```

## Metadata Management

### Tag Pairs

PGN tag pairs can be managed:

```go
// Add/update tag
game.AddTagPair("Event", "World Championship")

// Get tag value
event := game.GetTagPair("Event")

// Remove tag
game.RemoveTagPair("Event")
```

### Position Formats

The game supports standard chess formats:

```go
// Get FEN string
fen := game.FEN()

// Get PGN
pgn := game.String()
```

## Best Practices

1. Move Management
   - Use `PushMove` for adding moves
   - Handle variations explicitly
   - Check move validity before adding

2. Game State
   - Check game outcome before moves
   - Handle automatic draws appropriately
   - Verify position validity

3. Navigation
   - Use proper navigation methods
   - Check position before moves
   - Maintain main line integrity

4. Draw Claims
   - Verify draw eligibility
   - Handle automatic draws
   - Check position repetition

## Known Limitations

1. Move Handling
   - No move timing information
   - Limited annotation support

2. Position Analysis
   - Basic draw detection
   - No evaluation support

3. Game Format
   - Limited PGN import/export
   - Basic FEN support

## Advanced Features

### Game Cloning

Create deep copies of games:

```go
// Clone game
newGame := game.Clone()
```

### Position History

Access full position history:

```go
// Get all positions
positions := game.Positions()
```

### Move Tree Navigation

Complex move tree handling:

```go
// Check position in tree
isStart := game.IsAtStart()
isEnd := game.IsAtEnd()

// Navigate tree
game.NavigateToMainLine()
```

## Future Improvements

1. Move Management
   - Enhanced variation support
   - Improved move annotation
   - Move timing support

2. Game Analysis
   - Position evaluation
   - Deep draw detection
   - Tactical analysis

3. Format Support
   - Enhanced PGN support
   - Extended FEN capabilities
   - Additional export formats