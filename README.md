# KnightMoves

A SwiftUI iOS app that finds the shortest knight path between two squares on a chessboard.

## Features

- Choose board size 6x6 to 16x16 with a slider
- Tap two squares to set start/finish — a knight pawn appears on start
- Press "Show path!" to highlight every knight path within 3 moves, shortest drawn as a red line, press again to hide
- If no path within 3 moves, the app says so (message clears after 3 seconds)
- Reset board, or go back to change board size

## How pathfinding works

`GameViewModel.knightPaths(start:end:maxMoves:)` runs BFS over the 8 legal knight moves ((±1,±2) and (±2,±1)), staying inside the board and never revisiting a square. It collects all paths up to 3 moves (maxMoves=3), and `getBestPath` returns the shortest.

## Tech

- SwiftUI, MVVM (GameViewModel, WelcomeViewModel)
- Swinject 2.9.1+ via SPM for dependency injection — DIContainer registers screens/view models, board size passed as argument
- Custom SwiftUI Shape (`ChessboardView`)
- iOS 17.5 target

## Project structure

- `KnightMoves/Master/KnightMovesApp.swift`
- `DI/DIContainer.swift`
- ViewModels
- Views (WelcomeScreen, GameView, ChessboardView)
- `Assets.xcassets`
- `KnightMovesTests/PathCalculationTests.swift`
- `KnightMovesUITests`

## How to Run

1. Clone: https://github.com/billpol1997/KnightMoves.git
2. Open `KnightMoves.xcodeproj`
3. Select an iPhone simulator
4. Run (Cmd+R)

Swinject is fetched via SPM on first build.

## Tests

Unit tests in `PathCalculationTests.swift` cover bounds checking, reachable paths, out-of-bounds input, impossible paths, and shortest-path selection (Cmd+U). A UI test target is also included.
