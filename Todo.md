# Todo

- Show missed coordinates on opponent board
- Darken a tile on mouseover
- Change cursor display when mouseover on tile
- End a Game
    - Show the winner
    - Show the loser
- Leave Game
    - Terminate game if player1 leaves
    - Pending if player2 leaves
- Add game instructions on the game screen
- Clean up info callbacks on GameLive
- Delegate :set_islands and :guessed_coordinates info callbacks to BoardLive
- Make the UI better
- Add basic auth
- Create a Lobby
- Add game start instructions on the lobby screen
- Build a lobby chat so players can talk
- Internationalization with gettext
- Add a select2 dropdown on the "game" select with a list of running games
- Build a game chat so players can talk
- Deploy on Gigalixir

## Event & Info callbacks

### events

#### Game

- new_game
- join_game

## Board 

- choose_island
- position_island
- set_islands
- guess_coordinate

### infos

#### Game

- count_games
- clean_error_message
- after_join
- presence_diff
- new_player
- handshake
- update_child_assigns
- set_islands 
- guessed_coordinates 