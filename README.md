# weather

A one-page hourly weather chart built for every screen size, down to the Apple Watch.

- Scroll the hourly chart sideways under a fixed line. It shows cloud cover from the top, chance of rain and rainfall from the bottom, temperature and dew point, the sun and moon phase, and sunrise and sunset times.
- Drag across the 10-day strip to scrub through the week, or tap a day to jump to it.
- Rainbow odds are estimated from the sun's height, the chance of rain and gaps in the cloud, including the odds of a double rainbow.
- Tap the temperature to switch between °F and °C, and tap the time to switch between 12- and 24-hour.
- Forecasts come from [Open-Meteo](https://open-meteo.com), which needs no API key. The page uses your location if you allow it, and Seattle otherwise.

On a watch, open the GitHub Pages link (for example from Messages). The chart fills the screen and you can swipe sideways to move through the hours.

**Crown scroll (experiment, on by default on a watch):** turn the Digital Crown and the header scrolls away first; once the chart fills the screen, the crown moves through the hours, with the time pinned at the top. Tap the chart to switch between hourly and all days at once; tap again to go back, staying on the hour you're on. A tip explains this the first time. Turn it off, or show the tip again, in settings (i); with it off, the crown scrolls down to the 10-day strip as before.
