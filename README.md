# PUZZLEVERSE

**Ten brain games. One free app.** PUZZLEVERSE is a responsive browser-based puzzle collection.

## Games
1. 2048
2. Sudoku
3. Word Search
4. Jigsaw Shuffle
5. Minesweeper
6. Memory Match
7. Sliding Puzzle
8. Connect Four (simple computer opponent)
9. Maze Runner
10. Gem Match

## Run locally
Open `index.html` in a modern browser. No build step, package installation, API key, or database is required.

## Deploy
The repository is connected to Cloudflare Pages. The site is a static app served from the repository root; `index.html` is the entry point.

## Progress and privacy
Scores and bests are stored in browser localStorage on the current device. Use Export progress and Import progress to back up or move progress. No account, analytics, tracking scripts, paid APIs, or external database are used.

## Offline
After the first HTTPS visit, the service worker caches the app shell. For local testing, use localhost or HTTPS rather than opening the file directly.
