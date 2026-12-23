# Big Red Volleyball HQ

An unofficial fan app for Nebraska Cornhuskers women's volleyball: live stream finder, replays, season-by-season results with set scores, and the roster. A single static file (`index.html`) with no build step.

Not affiliated with or endorsed by the University of Nebraska. Data comes from huskers.com and news coverage through the 2026 season.

## Host it with GitHub Pages
1. Push this folder to a GitHub repository.
2. Repository **Settings > Pages > Build and deployment**: source **Deploy from a branch**, branch `main`, folder `/ (root)`.
3. Your site will be at `https://<your-username>.github.io/<repo-name>/`.

## YouTube in-page results (optional)
Without a key, the Watch and Replays buttons open YouTube search results in a new tab. To see results inside the app and play them in a pop-up player, click the gear icon and paste a free YouTube Data API v3 key (Google Cloud Console > APIs & Services > YouTube Data API v3). The key is stored only in the visitor's browser. Restrict it to your site's URL in the Google Cloud console.

## Updating for 2027
Edit the data at the top of the `<script>` in `index.html`:
- `SEASONS_BASE` - add a row for the new season and set `BASE_YEAR` and `AS_OF`.
- `G26` - the game-by-game list (copy its pattern for a new year, or use the in-app Update button).
- `PLAYERS_BASE` and `STAFF_BASE` - the roster.

Or use the in-app **Update** button: copy the schedule or roster prompt into any Claude chat with web search, paste the JSON back, preview and save. Saved updates live in that browser's local storage only, so for everyone to see them, put the data in `index.html` and push.
