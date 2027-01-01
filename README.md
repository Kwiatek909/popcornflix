# Popcornflix - Desktop App

An unofficial desktop application built with Python and `pywebview` that serves a local interface for browsing movies, TV shows, and trailers via TMDb alongside access verification.

## How to Use

Download the executable from this repository via Releases and run the application. Graphics are bundled inside the executable, while the `settings` folder is stored next to the executable and created automatically on first run.

## Settings

Open **Settings** from the top navigation bar to configure the application:

- **Language:** Switch between supported interface and catalog languages (`en`, `pl`, `es`, `de`, `fr`, `it`, `pt`). Changing the language saves `settings.json` inside the `settings` folder next to the executable and reloads the view.
- **Application:** Close the application cleanly from the settings panel (requires a second click to confirm).

## Project Contents

- Local HTTP server.
- Remote access verification and ID management (`settings/id.txt`).
- Settings management (`settings/settings.json`), including interface language selection and app exit.
- Catalog browsing for trending titles, movies, TV shows, Marvel Studios, search, and trailers.
- Bundled graphics assets and Windows WebView2 integration.

## Important Information

The `settings` folder (`settings.json` and `id.txt`) is created automatically next to the executable when you start the app. To get an ID, contact me.

This project is unofficial and provided as-is. It is not affiliated with TMDb, Marvel, or third-party streaming or video providers. Availability and playback in third-party embeds are not guaranteed.

Your antivirus or Windows Defender may flag this .exe file as a false positive (this is common with PyInstaller-built applications).

If you run into issues, feel free to report them in the GitHub **Issues** tab and I may check them when possible.
