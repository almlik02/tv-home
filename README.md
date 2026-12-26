# TV Home

A dark home screen for a TV web browser, made to be used with a remote control.

- **Live TV:** news channels, played with YouTube's embedded player
- **Headlines:** summaries from the public RSS feeds of DW and The New York Times
- **Weather:** five-day forecast from Open-Meteo for the city you choose
- **Radio:** keeps playing while you browse
- **Websites:** shortcuts that open outside the app

Arrow keys move, OK opens or pauses, Left and Right change channel, Back closes.

## Change the content

Everything is in `index.html`. Edit the `LIVE`, `FEEDS`, `RADIO`, `SITES` and `CITIES` lists near the top of the script.

If a live channel says it is unavailable, its stream was probably restarted. Update its `video` value with the ID from the channel's current live video.

The chosen city is saved only in the TV's browser.

## Publish

The page is served by GitHub Pages from the `main` branch. Changes go live a minute or so after they are committed.
