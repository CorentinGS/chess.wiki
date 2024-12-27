# Chess Position Implementation

## Overview

The `Position` type represents a complete chess position state, including piece placement, castling rights, en passant possibilities, move counts, and the side to move. It supports FEN notation and provides methods for position manipulation and validation.

## Core Components

### Position Structure

```go
type Position struct {
    board           *Board           // Current board state
    castleRights    CastleRights    // Available castling options
    validMoves      []Move          // Cache of legal moves
    halfMoveClock   int             // Half-move counter
    moveCount       int             // Full move counter
    turn            Color           // Side to move
    enPassantSquare Square          // En passant target square
    inCheck         bool            // Whether current side is in check
}
```

### Castle Rights

The `CastleRights` type manages castling availability:

```go
type CastleRights string   // FEN format (e.g., "KQkq")

type Side int
const (
    KingSide  Side = iota + 1  // Kingside castle
    QueenSide                  // Queenside castle
)
```

## Position Management

### Creation

Create positions using predefined functions:

```go
// Standard starting position
pos := StartingPosition()

// From FEN string
pos, err := decodeFEN("rnbqkbnr/pppppppp/8/8/8/8/PPPPPPPP/RNBQKBNR w KQkq - 0 1")
```

### State Updates

The position can be updated through various methods:

```go
// Apply a move
newPos := pos.Update(move)

// Change turn
newPos := pos.ChangeTurn()
```

### Position Analysis

```go
// Get valid moves
moves := pos.ValidMoves()

// Check position status
method := pos.Status()

// Access current board state
board := pos.Board()
```

## Position Components

### Board State

The position maintains the board state including:
- Piece positions
- Side to move
- Castling availability
- En passant targets

### Move Validation

The position handles move validation through:
- Valid move generation
- Check detection
- Castle rights verification
- En passant validation

### Move Counters

Two separate counters are maintained:
- Half-move clock (fifty-move rule)
- Full move counter

## Position Operations

### Position Update

The `Update` method handles position updates including:
- Piece movement
- Castle rights updates
- En passant square updates
- Move clock management

Example:
```go
newPos := pos.Update(move)
```

### Castling Rights

Castling rights are updated based on:
- King moves
- Rook moves
- Rook captures

Example:
```go
if pos.CastleRights().CanCastle(White, KingSide) {
    // Can castle kingside
}
```

### En Passant Handling

En passant squares are tracked for:
- Pawn double moves
- En passant captures

## Position Comparison

The position implements comparison methods:

```go
// Check if two positions are the same
same := pos.samePosition(otherPos)

// Generate unique position hash
hash := pos.Hash()
```

## Serialization

### FEN Format

The position supports FEN notation:
```go
// Convert to FEN
fen := pos.String()

// Create from FEN
pos.UnmarshalText([]byte(fen))
```

### Binary Format

Binary serialization is supported:
```go
// Convert to binary
data, err := pos.MarshalBinary()

// Create from binary
pos.UnmarshalBinary(data)
```

## Best Practices

1. Position Updates
   - Always use `Update` for position changes
   - Don't modify position fields directly
   - Handle move validation properly

2. Position Comparison
   - Use `samePosition` for position comparison
   - Consider all relevant fields
   - Handle move count appropriately

3. Move Validation
   - Cache valid moves when possible
   - Check castle rights before moves
   - Validate en passant properly

4. Serialization
   - Use FEN for human-readable format
   - Use binary for efficient storage
   - Handle all position components

## Future Improvements

1. Move Generation
   - Iterator-based move generation
   - Improved move validation
   - Enhanced caching

2. Serialization
   - Compressed binary format
   - Alternative notation support
   - Improved FEN parsing