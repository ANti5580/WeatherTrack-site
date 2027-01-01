# WeatherTrak

A UK weather dashboard that refreshes its forecast data every 15 minutes while open, with navigable hourly forecasts and feels-like temperatures, a temperature graph, a daily outlook, a five-day forecast, wind in mph, and timed weather reminders.

## Open it

The site is a single static page. Open `index.html` in a browser or publish the repository with GitHub Pages.

## Location and saved details

Search for a town or postcode, or use the location button. The selected place and reminders are saved in browser storage on that device and browser. No account or login is needed. Browser storage does not sync to other devices.

## Forecasts and reminders

Open-Meteo supplies the forecast, with the UK Met Office model shown as a comparison when available. Add a reminder time and choose every day, weekdays, weekends, or specific days. The page alerts you 15 minutes beforehand and again when the reminder time arrives, with the forecast for that time. Its in-page alert stays visible until dismissed, and browser notifications request that they remain until cleared (device settings can still control how long system notifications appear). Allow browser notifications when prompted. The page needs to remain open for reminders; browser or operating system suspension can delay them. Notifications while the page is closed would need a hosted push service or a native app.

## Add to an iPhone Home Screen

Open the site in Safari, tap **Share**, then **Add to Home Screen**. If you already added WeatherTrak, remove the old Home Screen shortcut and add it again to refresh its icon.
