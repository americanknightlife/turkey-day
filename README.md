# 🦃 JuJu and Opa's Turkey Day

A simple one-page arcade shooter. You control JuJu's bean cannon at the bottom of
the screen — rotate it and fire **string beans** at Thanksgiving dinner items
falling from the sky: turkeys, ducks, deer, footballs, and pie.

**The rule:** a high score can only be claimed after you say something you are
thankful for.

## Play

Open `index.html` in a browser, or host it on GitHub Pages
(`https://<user>.github.io/<repo>/turkey-day/`).

No build step, no dependencies — it's a single HTML file plus one JSON file.

## Controls

| Action        | Keys / Input                     |
|---------------|----------------------------------|
| Rotate cannon | `←` / `→` or move the mouse      |
| Fire          | `Space` or click / tap           |
| Pause         | `P`                              |
| Start / Restart | `Enter` or click the button    |

## Scoring

| Item     | Points | Notes                                  |
|----------|--------|----------------------------------------|
| Football | 100    | Fast and rare                          |
| Pie      | 150    | Tiny bonus, very fast                  |
| Deer     | 75     | Worth aiming for                       |
| Turkey   | 50     | The main course — don't miss these     |
| Duck     | 30     | Waddles in occasionally                |
| Acorn    | −life  | **Do not shoot it** — costs a life     |

Missing a turkey, duck, deer, football, or pie costs a life (you start with 3).
Consecutive hits build a **combo multiplier** (up to ×5). Difficulty ramps up
as your score grows.

## High scores & the thankful-for rule

- On game over, the **Claim High Score** button stays disabled until you enter
  a name **and** something you are thankful for.
- Your entry is saved to `localStorage` on your device and shown in the
  all-time leaderboard (merged with `thankful.json`).

## Adding your entry to the shared leaderboard (`thankful.json`)

Browsers can't write to files in the repo, so shared entries are added by
committing to `thankful.json`. After claiming a score, use the
**Download my entry as JSON** button, then either:

1. **Edit manually** — paste your object into `thankful.json` (it's a plain
   JSON array), or
2. **Open a pull request** with your added entry.

Entry format:

```json
{
  "name": "Your Name",
  "score": 1200,
  "thankful": "Something you're thankful for",
  "date": "2026-11-26"
}
```

If `thankful.json` can't be loaded (for example when opening the file directly
via `file://`), the game still works using local scores only.

## License

Public domain / MIT — have fun, and happy Thanksgiving. 🥧
