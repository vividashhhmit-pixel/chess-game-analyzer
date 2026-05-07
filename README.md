# chess-game-analyzer
Chess Game Analyzer using Stockfish and Machine Learning is a web-based application that analyzes chess games from PGN files and provides detailed insights into player performance. The system uses the Stockfish engine to evaluate moves, calculate centipawn loss (CPL), classify moves as good moves, inaccuracies, mistakes, or blunders, and generate player accuracy scores.

The project also integrates a machine learning model trained on historical Lichess game data to predict the likely winner based on player ratings and game length. A graphical evaluation chart visualizes how the advantage changes throughout the game, while a move table provides move-by-move analysis for both players.

The application is built using Python and Flask, with libraries such as python-chess, scikit-learn, and matplotlib for chess parsing, machine learning, and visualization.
