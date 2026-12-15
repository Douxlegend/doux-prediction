# Doux Prediction: data.json format

The site reads `data.json` from the same folder. Change only this file to update the board; it must still parse as JSON.

## Top-level fields
date (YYYY-MM-DD, IST day), day_title, day_note, updated ("YYYY-MM-DD HH:MM IST"),
prematch_updated (same format or null; set by the pre-match runs), fan_note, rules,
matches[], picks[], results{}, log {start, start_date}. (No old_log here: this file is public.)

## A match
{
  "id": "2026-12-16-mancity-bradford",          // date-of-kickoff-in-IST + home + away
  "comp": "EFL Cup, quarter-final",
  "league": "cups",   // picker key, REQUIRED from now on. One of: epl laliga seriea bundesliga ligue1 eredivisie
                      // primeira belgian | ucl uel uecl unl euroq euro | cwc wcq wc intl | cups other
                      // (if missing, the page guesses from comp). Leagues with no games that day are hidden.
  "kickoff_ist": "2026-12-16T01:30",            // India time, no offset
  "home": "Man City", "away": "Bradford City",
  "colors": {"home": "#6cabdd", "away": "#7a1f3d"},  // hex kit colour or null (grey crest)
  "odds": {"home": 1.11, "draw": 9.50, "away": 17.00, "where": "bet365 via MightyTips, 15 Dec"},
  "form": {"home": "...", "away": "..."},
  "injuries": {"home": "...", "away": "..."},
  "style": {"home": "...", "away": "..."},
  "attack": "who attacks more, one line",
  "crowd": "what pundits, tipsters, markets, fans favour",
  "sources": [{"name": "Sports Mole", "url": "https://..."}],   // https only
  "lineups": null  OR  {
     "status": "probable" | "confirmed",
     "source": "Sports Mole preview, 14 Dec",
     "home": {"formation": "4-2-3-1", "rows": [[GK],[defenders L->R],[mids L->R],...,[strikers]]},
     "away": {"formation": "4-3-3",   "rows": [ ...same, goalkeeper row first... ]}
  },
  "lineups_checked": "2026-12-15 13:10 IST",
  "score": null OR "2-1",      // final score; shown in place of the kickoff time
  "status": optional text under the score, e.g. "FT",
  "live": null OR {"status": "live" | "HT" | "FT", "minute": "62", "score": "1-0", "updated": "23:10 IST"}
          // in-play score for the live bar. Viewers see it only for games they have an open bet on
          // (matched by match id or team names). The page re-reads data.json every minute while one
          // of the viewer's games is on, so how live it is depends on how often a run writes it.
          // AUTO-SETTLE: when the game ends, write status "FT" and the 90-minute score. After extra
          // time or penalties write status "AET" or "PEN", score = final score, and "score90": "1-1"
          // (the 90-minute score). "PST", "CANC" or "ABD" voids bets on that match.
}

## results (keeps finished games so bets still settle after the day rolls over)
"results": {"<match id>": {"score": "2-1", "status": "FT", "score90": only for AET/PEN, "date": "2026-12-16"}}
The daily run copies every finished match here before it replaces matches[], and drops entries older
than about 14 days. Viewers' bets picked from the match list (they carry match_id and a bet type) are
settled by the page itself from matches[].live, a legacy final score, or this map, then tagged
"Auto-settled". Bet types: team win, draw, total goals over/under a line, one team's goals over/under
a line; all on 90 minutes; a whole-number line that lands exactly is void. Bets typed in by hand
("Other match") stay manual. A viewer can always change the result by hand, and a bet set back to
pending by hand is not auto-settled again.
A player in rows is {"name": "Foden", "n": 47} — n (shirt number) is optional; each player is drawn as a
shirt in the team colour with the number (or first letter). If players.json has
players["<exact name>"] = {"src": "img/players/<file>.jpg", "credit": "Author, CC BY-SA 4.0"}, that photo is used
instead and the credit shown. Only freely licensed photos (e.g. Wikimedia Commons), uploaded as artifact files. Rows run goalkeeper first, then defence, midfield, attack,
each row left to right. The page puts the away team at the top and the home team at the bottom.
Pre-match runs (about 1 hour before kickoff): replace the probable lineup with the official one,
add shirt numbers, set status "confirmed", update lineups_checked and prematch_updated.

## Picks (one list, two kinds)
{"date": "2026-12-15", "kind": "bet" | "suggestion", "match": "Man City v Bradford",
 "pick": "Man City to win", "odds": 1.80, "stake": 100,
 "status": "pending" | "won" | "lost" | "void" | "cashed", "score": "3-0", "pnl": only for cashed}
- kind "suggestion": Claude's pick. Shown under Matches > My suggestions. Never counts in the balance.
- kind "bet": a bet the USER told Claude they placed, with their exact stake and odds. Shown under
  My account. Only these settle into the balance and the day-by-day log.
- (The page also reads status "suggested" as a pending suggestion and "placed" as a pending bet.)
- P/L: won = stake x (odds - 1); lost = -stake; void = 0; cashed = pnl.
- When the user says they bet a suggestion, add a separate "bet" entry with their stake and odds;
  keep the suggestion as it is.

## Daily 9 AM IST run
Settle yesterday's pending picks with final scores; replace date, day_title, day_note, updated and
matches with the new day's games; add up to 2 suggestions; keep everything else.
