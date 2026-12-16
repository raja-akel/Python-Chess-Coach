Started this project to supplement my hobby for learning chess.

I am not a fan of the fact that chess.com makes users pay to analyze their games, so I'm developing a tool to help analyze games, practice against a chess coach of various levels (or ELOs) and even play chess with a friend.

I'm using the open source stockfish engine to evaluate games, with the Python stockfish library/api to interface with it.  

## Getting started

### 1. One-time setup

1. Install [uv](https://docs.astral.sh/uv/getting-started/installation/):
   - Windows (PowerShell): `powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"`
   - macOS / Linux: `curl -LsSf https://astral.sh/uv/install.sh | sh`
2. Clone the repo and install Python and the dependencies (uv reads `.python-version` and `uv.lock`):
   ```bash
   git clone https://github.com/raja-akel/Python-Chess-Coach.git
   cd Python-Chess-Coach
   uv sync
   ```
3. Create your settings file from the template, then fill it in:
   ```bash
   cp parameters_template.env parameters.env
   ```
   | Setting | What it is |
   |---|---|
   | `USERTAG` | Your chess.com username |
   | `EMAIL` | Contact email sent to the chess.com API (their usage policy asks for one) |
   | `IMPORT_OPPONENT_COUNTRIES` | `TRUE` to look up each opponent's country when importing (default for the import script) |
   | `STOCKFISH_PATH`, `DEPTH` | Only needed for the coach scripts, not for the statistics dashboard |
4. Download your games (see below). The first run fetches your whole history, and looking up opponent countries can take a while: about half a second per opponent.

### 2. Refreshing your data

Run the import script from the project folder whenever you want your latest games:

```bash
uv run python import_all_chess_dot_com_games.py
```

It resumes from the latest month already in `<username>_all_games.pgn`, so later runs are quick. Opponent countries are cached in `data/opponent_countries.json`, so only new opponents are looked up.

Settings come from `parameters.env`; command-line arguments override them for that run only:

| Argument | Overrides | Effect |
|---|---|---|
| `--username NAME` | `USERTAG` | Download another player's games into `NAME_all_games.pgn` |
| `--no-opponent-countries` | `IMPORT_OPPONENT_COUNTRIES` | Skip the (slow) country lookup |
| `--opponent-countries` | `IMPORT_OPPONENT_COUNTRIES` | Do the country lookup even if the setting is `FALSE` |

For example, a quick refresh without country lookups:

```bash
uv run python import_all_chess_dot_com_games.py --no-opponent-countries
```

### 3. Running the dashboard

```bash
uv run streamlit run chess_statistics_dashboard.py
```

It opens in your browser at http://localhost:8501 and shows the player set in `USERTAG`. After a refresh, press **Reload data** in the sidebar. The dashboard only includes games after 28 February 2025 (`DEFAULT_START_DATE` in `chess_statistics_dashboard.py`).
