# Features

The Features section documents user-facing capabilities and their flows. Use these pages to understand expected behavior and UI scope.

## Feature index

- [[games]]
- [[live-game]]
- [[game-type-creation]]
- [[variations]]
- [[player-team-management]]
- [[search]]
- [[history]]
- [[completed-game-view]]
- [[statistics]]
- [[author-profiles]]

## Folder contents

- `games.md`: Overview of game-related features and flows
- `active-game.md`: Live gameplay UI and interactions
- `game-type-creation.md`: Creating and editing game types
- `variations.md`: Game variations supported
- `player-team-management.md`: Managing players and teams
- `search.md`: Search experience
- `history.md`: Completed games and history browsing
- `completed-game-view.md`: Details view for completed games
- `statistics.md`: Stats views and calculations
- `author-profiles.md`: Authoring profile concept

## Creation flow (overview)

Starting a game follows this sequence:

1. Select a game type
2. Choose team size (singles or doubles) if the game type allows
3. Pick participants accordingly (two players for singles; two teams for doubles)
4. Enter the Live Game view and log events

The live manager receives `gameType`, `teamSize`, and selected participants and powers `LiveView` and `ActiveGamePreviewBar`.
