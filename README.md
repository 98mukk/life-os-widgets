# XP Widget for Notion

A self-contained HTML widget that displays an XP progress bar, current rank, and rank progression ladder. Designed for embedding in Notion via an embed block.

## Hosting on GitHub Pages

1. **Push this repo to GitHub.** Make sure the `widgets/` folder (containing `xp-widget.html`) is in the repository root.

2. **Enable GitHub Pages:**
   - Go to your repo on GitHub
   - Navigate to **Settings > Pages**
   - Under **Source**, select `main` branch (or whichever branch you use)
   - Set the folder to `/ (root)`
   - Click **Save**

3. **Get your URL.** After a minute or two, your site will be live at:
   ```
   https://<your-username>.github.io/<repo-name>/widgets/xp-widget.html
   ```

## Embedding in Notion

1. In Notion, type `/embed` and select the **Embed** block.
2. Paste your GitHub Pages URL with the desired parameters (see below).
3. Resize the embed block as needed. The widget works at any width from 260px to 700px.

## URL Parameters

All values are optional and have defaults.

| Parameter   | Default   | Description                  |
|-------------|-----------|------------------------------|
| `xp`        | `0`       | Current XP amount            |
| `rank`      | `GENIN`   | Current rank name            |
| `target`    | `500`     | XP needed for next rank      |
| `nextrank`  | `CHUNIN`  | Next rank name               |

### Example URLs

Default state (fresh Genin):
```
https://<you>.github.io/<repo>/widgets/xp-widget.html
```

Mid-progress Genin:
```
https://<you>.github.io/<repo>/widgets/xp-widget.html?xp=230&rank=GENIN&target=500&nextrank=CHUNIN
```

Chunin working toward Tokubetsu Jonin:
```
https://<you>.github.io/<repo>/widgets/xp-widget.html?xp=175&rank=CHUNIN&target=750&nextrank=TOKUBETSU%20JONIN
```

## Updating Your XP

To change the displayed values, simply update the URL parameters in your Notion embed block. No code editing required.

1. Click the embed block in Notion
2. Update the URL with your new `xp` value (and other params if your rank changed)
3. The widget re-renders with the new values

## Design

- Dark background (#191919) with monospace typography
- Dark red (#8B0000) accent on the progress bar and rank markers
- Animated shimmer effect on the progress bar fill
- Industrial brutalist / tactical telemetry aesthetic
- All uppercase, sharp corners, ASCII framing elements
- Zero external dependencies
