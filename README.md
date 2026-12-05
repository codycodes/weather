# weather

A one-page hourly weather chart built for every screen size, down to the Apple Watch.

- Scroll the hourly chart sideways under a fixed line. It shows cloud cover from the top, chance of rain and rainfall from the bottom, temperature and dew point, the sun and moon phase, and sunrise and sunset times.
- Drag across the 10-day strip to scrub through the week, or tap a day to jump to it.
- Rainbow odds are estimated from the sun's height, the chance of rain and gaps in the cloud, including the odds of a double rainbow.
- Tap the temperature to switch between °F and °C, and tap the time to switch between 12- and 24-hour.
- Forecasts come from [Open-Meteo](https://open-meteo.com), which needs no API key. The page uses your location if you allow it, and Seattle otherwise.

On a watch, open the GitHub Pages link (for example from Messages). The chart fills the screen and you can swipe sideways to move through the hours.

**Crown scroll (experiment, on by default on a watch):** the chart fills the screen, with a little space at the top and bottom so the rounded corners don't cut it off, and turning the Digital Crown moves through the hours. Tap the time at the top for a full-screen details sheet (temperature, conditions, air quality, feels like, wind, moon), and tap × or Done to close it. While the details are open, the crown scrolls the details instead of the hours. Tap the chart to see all days, one row per day with a needle on the hour you're on, then tap a spot in a day to jump straight to that time in the hourly chart. When you're away from the current hour, a Now button in the corner brings you back. A tip explains this the first time. In settings (i) you can change the edge space (None, S, M, L), turn crown scroll off, or show the tip again; with it off, the crown scrolls down to the 10-day strip as before.
