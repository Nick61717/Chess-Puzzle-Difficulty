# Chess-Puzzle-Difficulty

# Chess Puzzle Difficulty

What makes a chess puzzle hard? This project analyzes 50,000 puzzles from the Lichess puzzle database to find which features drive puzzle rating.

## Approach
- Sampled 50,000 puzzles from the Lichess dataset (Hugging Face: `Lichess/chess-puzzles`)
- Engineered features from each puzzle's FEN string with python-chess: legal move counts for each side, material difference, and piece counts
- Compared puzzle themes, solution length, and position features against puzzle rating
- Fit linear regression models (80/20 train/test split) to predict rating

## Key findings
- Solution length is the strongest single factor, explaining about 29.4% of rating variance on its own
- Theme-level mean solution length correlates with mean rating at r = 0.82
- Checkmate themes rate lower than other themes of the same length

## Run it
Open the notebook in Colab, or install the dependencies locally:

    pip install -r requirements.txt

## Authors
Alex Cho, Jackman Chu, Nick Owens
