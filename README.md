# BlueBot2

Rewrite of BlueTot/bluebot-chess-engine in C++ with additional optimisations. The engine uses Disservin's chess move generation library and is currently a work in progress.

## Performance

* Rated 2000+ on Chess.com Rapid (10+0)
* Defeated 2100+ rated players on Chess.com
* Defeated Lichess Stockfish 6 (~2100)
* Defeated Komodo 18 (2200) on Chess.com
* Plays comfortably at depth 9
* Approximately 2 million nodes per second (machine-dependent)

## Features

* Alpha-beta fail-hard negamax search
* Quiescence search
* Piece-square table (PST) evaluation
* Move ordering
* MVV-LVA capture ordering
* Null move pruning
* Transposition table
* Principal variation move ordering
* Killer heuristic move ordering
* Iterative deepening
* Aspiration windows with re-searching
* Titans opening book support

## Installation (Linux)

Clone the repository:

```bash
git clone https://github.com/Aaron-K6/blackbotengine.git
```

Build from source in Release mode:

```bash
cmake -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build
```

Install Python dependencies:

```bash
pip3 install python-chess
```

## Running the Engine

Run the engine directly:

```bash
./build/engine <fen> <max-search-depth>
```

### Example

```bash
./build/engine "rnbqkbnr/pppppppp/8/8/8/8/PPPPPPPP/RNBQKBNR w KQkq - 0 1" 8
```

## Player vs Computer Mode

Launch the interactive version:

```bash
python3 main.py <player-turn> <search-depth> <starting-fen>
```

Parameters:

* `player-turn` = `white` or `black`
* `search-depth` = desired engine depth
* `starting-fen` = optional (defaults to the standard starting position)

### Example

```bash
python3 main.py white 8
```

## License

This project is licensed under the GNU General Public License v3.0 (GPL-3.0).
