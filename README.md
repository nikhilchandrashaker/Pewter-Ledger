# The Ledger: 2026 Tampa Bay Buccaneers

A five-issue data-journalism magazine by **Nikhil Chandrashaker** covering Preseason Week 1 through Regular Season Week 15 (bye in Week 10). Independent fan analysis; not affiliated with the Buccaneers or the NFL.

Data is current through **Dec. 20, 2026** (Issues 1-4 as of Dec. 11).

## Files

| File | Contents |
|---|---|
| `Ledger_Complete_2026_Buccaneers.pdf` | All five issues, 60 pages, with bookmarks per issue |
| `Ledger_Issue1.pdf` | Preseason Weeks 1-3 + Week 1 (at CIN) |
| `Ledger_Issue2.pdf` | Weeks 2-5 (CLE, MIN, GB, at DAL) |
| `Ledger_Issue3.pdf` | Weeks 6-9 (PIT, at CAR, ATL, at CHI) |
| `Ledger_Issue4.pdf` | Bye-week ledger + Weeks 11-13 (at DET, CAR, LAC) |
| `Ledger_Issue5.pdf` | Weeks 14-15 (at BAL, NO) |
| `source/` | Python scripts that generate everything (see "Rebuilding") |

## What each week covers

1. **On-field analytics:** result, EPA per play, rushing efficiency (Y/A) vs. passing production, turnover margin, Pythagorean wins.
2. **Front office and coaching:** GM Jason Licht's moves (extensions, waiver claims, rookies such as Rueben Bain Jr. and Josiah Trotter) and Todd Bowles / Zac Robinson decisions.
3. **Transactions and roster churn:** cutdown, practice-squad signings and elevations (Easton Stick, Ifeatu Melifonwu, J.J. Roberts), claims, waivers, IR moves.
4. **Injuries and IR impact:** game-status designations, practice participation where available, IR placements and returns (Mayfield, McMillan, Rozeboom, Gainwell, Winfield), man-games lost.

Each issue also has a Data Desk: rolling EPA, rush vs. pass efficiency, turnover margin, Pythagorean vs. actual wins, a roster-churn timeline, a stacked IR man-games-lost chart, and a game log. Issue 4 adds a with/without-Winfield split and a test of whether injuries track EPA.

## Sources

- Pro-Football-Reference: team schedule/results, game log (plays, yards, turnovers, expected points), injury grid.
- Buccaneers.com: official transactions log, injury reports, game recaps and notes.
- AP, ESPN, NBC Sports and other game stories for context and quotes.

## Definitions and method

- **EPA** is PFR's expected points added. Offense EPA/play = offensive EP / Bucs plays (sacks included). Defense EPA/play = defensive EP / opponent plays. Higher is better for both.
- **Net pass Y/A** = net passing yards / (attempts + sacks).
- **Turnover margin** = takeaways minus giveaways.
- **Pythagorean wins** = games x PF^2.37 / (PF^2.37 + PA^2.37). Through 12 games: 263 PF, 259 PA = 6.1 expected wins vs. 4 actual (matches PFR's 6.1-5.9).
- **Man-games lost** = one player listed Out, Doubtful or on IR for a game, plus documented inactives. Units: Offense, Front seven, Secondary. "Reserve-IR holdovers" (waived-injured at cutdown) are shown separately so they don't inflate the picture.
- **Practice labels:** DNP / LP / FP.

## Known limitations

- Week 15 EPA is from the nflverse play-by-play model, not PFR, and is provisional. Swap in PFR's expected points once posted.
- Issue 5 was built with its own script (`issue5.py`, data included at the top), separate from the Issue 1-4 scripts.

- Practice-participation labels appear only for weeks where the club's published reports were retrieved; other weeks show game-status designations only.
- Man-games lost is built from designations, not snap data. Questionable players who sat but weren't documented are not counted.
- Baker Mayfield missed three games (Weeks 4-6) as **Out** with a thumb injury; he was never placed on IR.
- Preseason coverage is thinner (scores, notes and transactions, no EPA).
- Outlet accounts occasionally disagreed (for example, how many games Mayfield missed). I used the game log: Mayfield started 9 of 12, Daniels 3.
- The writing interprets the data; the "why" explanations are reporting and analysis, not proof. The injury-vs-EPA check is r = +0.13 over 12 games, which is essentially no relationship.

## Charts and design

All charts are generated in matplotlib at 300 DPI using the official colors: Buccaneer Red `#D50A0A`, Pewter `#34302B`, Bay Orange `#FF7900`, Black `#0A0A08`. No images were pulled from the web. Layout uses ReportLab with Liberation fonts.

## Rebuilding

```
pip install reportlab matplotlib pillow pypdf
cd source
python issue1.py        # writes Ledger_Issue1.pdf
python issues234.py     # writes Issues 2-4
python issue5.py        # writes out/Ledger_Issue5.pdf
```
Scripts write to `/mnt/user-data/outputs/` and `charts/`; change paths at the top of `issue1.py` / `issues234.py` if running elsewhere. Game data lives in `data.py`; week-by-week text lives in `content*.py`.
