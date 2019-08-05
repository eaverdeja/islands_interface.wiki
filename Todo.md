# Todo

- Show missed coordinates on opponent board
- Build a chat so players can talk
- Darken a tile on mouseover
- Change cursor display when mouseover on tile
- End a Game
    - Show the winner
    - Show the loser
- Leave Game
    - Terminate game if player1 leaves
    - Pending if player2 leaves
- Clean up info callbacks on GameLive
- Delegate :set_islands and :guessed_coordinates info callbacks to BoardLive
- Make the UI better
    - Terminate game if player1 leaves
- Add basic auth
- Create a Lobby
- Internationalization with gettext
- Add a select2 dropdown on the "game" select with a list of running games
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