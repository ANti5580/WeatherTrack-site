# Daylight weather

A small static weather page with an hourly view, a five-day outlook, a model comparison, and local reminders. It starts without a location. Search for a town or postcode, or choose to use the device location. Location choices are kept in the browser and are not written into this repository.

## Open it

Open `index.html` in a current browser. Weather data loads from Open-Meteo over the internet. Location search uses Open-Meteo Geocoding. The source comparison shows the Open-Meteo blended forecast alongside its UK Met Office model where that model is available. The model comparison is useful context, but it is not a second independent provider.

## Publish it with GitHub Pages

1. In the repository, choose **Add file → Upload files**, then upload `index.html` (you can also include this README).
2. Choose **Commit changes**.
3. Open **Settings → Pages**. Under **Build and deployment**, choose **Deploy from a branch**, select `main` and `/ (root)`, then save.
4. GitHub will show the site address on the Pages screen after it finishes publishing.

The free GitHub Pages option is a public website. Don’t put private information in the repository.

## Reminders

Add a time and an optional label such as “School pickup.” The page checks 15 minutes before that time and shows the forecast for the matching hour. Reminders are stored in that browser on that device. Keep the page open for them to fire; browser or operating system tab suspension can delay a reminder. Notifications are requested when you add a reminder. For dependable alerts while the page is closed, this would need a hosted push-notification service or a native app.

## Weather data

- [Open-Meteo forecast API](https://open-meteo.com/en/docs)
- [Open-Meteo UK Met Office model](https://open-meteo.com/en/docs/ukmo-api)
- [Open-Meteo geocoding API](https://open-meteo.com/en/docs/geocoding-api)
