# Pennant College Planner

A college planner for high school students. It is a static web app with no build step.

## Run it locally

    python3 -m http.server 8000

Then open http://localhost:8000. Opening `index.html` directly will not load the database or college search.

## Files

- `index.html`: the app
- `colleges.json`, `unis.json`: college search data
- `sql-wasm.js`, `sql-wasm.wasm`: SQLite in the browser (sql.js)
