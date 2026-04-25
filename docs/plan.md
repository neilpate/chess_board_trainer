# Plan: Chess Board Coordinate Trainer

## TL;DR

A lightweight web app that helps users learn chess square coordinates. FastAPI backend serves a single page with an HTML5 Canvas chess board. Clicking a square shows its name (e.g. "e4") and color. Built with uv, tested with pytest. Minimal dependencies: FastAPI, Jinja2, uvicorn, pytest.

## Architecture

**Backend (Python/FastAPI)**
- FastAPI app serves the HTML page and a small API
- Jinja2 templates for the HTML page
- Pure-Python board logic module (square naming, color computation, coordinate mapping) — fully unit-testable with no web dependency

**Frontend (Vanilla JS + HTML5 Canvas)**
- Canvas draws the 8×8 board with alternating light/dark squares, rank/file labels
- JS click handler converts pixel coordinates → board coordinates → chess notation
- Displays clicked square name + color in a UI panel
- No JS framework, no build step

**Board orientation**: White's perspective (a1 = bottom-left) for now.

## Project Structure

```
chess_board_trainer/
├── pyproject.toml
├── .python-version
├── README.md
├── docs/
│   └── plan.md                 # This plan document
├── chess_board_trainer/
│   ├── __init__.py
│   ├── app.py                  # FastAPI app, routes, static/template config
│   ├── board.py                # Pure board logic (square names, colors, coord math)
│   ├── static/
│   │   ├── board.js            # Canvas drawing + click handling
│   │   └── style.css           # Minimal styling
│   └── templates/
│       └── index.html          # Main page template
└── tests/
    ├── conftest.py             # Shared fixtures (FastAPI test client)
    ├── test_board.py           # Unit tests for board logic
    └── test_app.py             # API/integration tests
```

Note: flat package layout (no `src/` indirection) — appropriate for a lightweight app that won't be distributed as a library.

## Dependencies

- **Runtime**: `fastapi`, `uvicorn[standard]`, `jinja2`
- **Dev**: `pytest`, `httpx` (for async FastAPI test client)

That's 5 packages total. No drawing library needed — Canvas is browser-native.

## Steps

### Phase 1: Project Scaffolding

1. Save this plan to `docs/plan.md` in the workspace
2. Run `uv init` in the workspace, configure `pyproject.toml` with project metadata and dependencies
3. Create `chess_board_trainer/` package with `__init__.py`, `static/`, `templates/`
4. Add dependencies: `uv add fastapi uvicorn[standard] jinja2` and `uv add --dev pytest httpx`
5. Create `tests/` directory with `conftest.py`

### Phase 2: Board Logic (`board.py`)

6. Implement `square_name(col, row) -> str` — converts 0-based (col, row) to chess notation ("a1"–"h8"), where (0,0) = a1
7. Implement `square_color(col, row) -> str` — returns "light" or "dark" based on parity rule: a1 is dark, (col+row) % 2 == 0 → dark
8. Implement `pixel_to_square(x, y, board_size, board_origin) -> (col, row)` — converts pixel coords to board coords, accounting for board being drawn from White's perspective (row 0 = rank 1 at bottom)
9. Write `tests/test_board.py`: test all corner squares, edge cases (off-board clicks), color parity for known squares

### Phase 3: FastAPI App (`app.py`)

10. Create FastAPI app with static file mounting (`/static`) and Jinja2 template directory
11. `GET /` — renders `index.html` template
12. `GET /api/square/{col}/{row}` — returns JSON `{"name": "e4", "color": "light"}` using board logic
13. Write `tests/test_app.py`: test `/` returns 200 + HTML, test `/api/square/4/3` returns correct JSON, test invalid coords return 400/422

### Phase 4: Frontend

14. Create `templates/index.html` — page skeleton with a `<canvas>` element and an info panel div
15. Create `static/style.css` — clean centered layout, info panel styling, nice font
16. Create `static/board.js`:
    - Draw 8×8 board on canvas with alternating colors (e.g. `#f0d9b5` / `#b58863`)
    - Draw file labels (a–h) below and rank labels (1–8) on left
    - On canvas click: compute which square was clicked, fetch `/api/square/{col}/{row}`, display result in info panel
    - Highlight the clicked square briefly

### Phase 5: Polish & Run

17. Add entry point so `uv run uvicorn chess_board_trainer.app:app --reload` works cleanly
18. Manual smoke test: open browser, click squares, verify correct names and colors
19. Ensure all tests pass: `uv run pytest`

## Decisions

- **Canvas over SVG**: Canvas is simpler for a uniform grid; SVG would be better if we needed per-square DOM elements, but we don't
- **API endpoint for square info**: slightly over-engineered for "click shows name" alone, but sets the foundation for training modes (server will need to track scores, generate challenges, etc.)
- **Flat package layout**: no `src/` indirection — appropriate for a lightweight app
- **No database**: all state is in-memory/client-side for now
- **White perspective only**: toggle deferred to later iteration
- **Pixel-to-square conversion in JS**: the click→square mapping happens client-side for responsiveness; the API call is for data enrichment and future-proofing

## Future (Out of Scope for This Phase)

- Training modes (name-the-square, click-the-named-square, timed challenges, speed run)
- Score tracking and difficulty progression
- Board orientation toggle
- Hosting configuration
