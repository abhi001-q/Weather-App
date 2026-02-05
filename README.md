# Weather App

A simple client-side weather lookup app that lets you search a city and view current conditions using the OpenWeatherMap API.

## Overview

- Enter a city name and press the search button.
- Displays temperature (°C), weather description, humidity, and wind speed.
- Shows contextual weather icon for Clouds, Clear, Rain, Mist, or Snow.
- Handles unknown locations with a friendly "location not found" state.

## Project Structure

- [index.html](index.html): Markup and layout
- [style.css](style.css): Styles for the UI
- [script.js](script.js): Fetches data and updates the DOM
- [weather/](weather/): Weather icons and error image (e.g., `cloud.png`, `clear.png`, `rain.png`, `mist.png`, `snow.png`, `404.png`)

## Tech Stack

- HTML, CSS, JavaScript (vanilla)
- OpenWeatherMap Current Weather API
- Font Awesome (icons)

## Setup

1. Obtain a free API key from OpenWeatherMap: https://openweathermap.org/api
2. Open [script.js](script.js) and set your key:
   ```js
   const api_key = "YOUR_API_KEY";
   ```
3. Ensure the `weather/` folder contains the icon images referenced by the app.

## Usage

- Option 1: Double-click [index.html](index.html) to open in your browser.
- Option 2: Serve locally (recommended for consistent asset paths):
  - Using VS Code, install the Live Server extension and click "Go Live".
  - Or run a simple static server (e.g., `npx serve` in the project folder).

Type a city name in the input and click the search button.

## Notes

- Temperature is converted from Kelvin to Celsius.
- Image paths in code use `/weather/...` and `weather/...`. If assets do not load when opened directly from the file system, use a local server so the root `/weather` path resolves correctly.
- Wind speed displays in `km/H` and may need adjustment depending on the API response units.
- Font Awesome loads via the kit script included at the bottom of [index.html](index.html).

## Troubleshooting

- "Location not found": Check the city spelling or try another city.
- No icons displaying: Verify files exist in [weather/](weather/) and the app is served from the project root.
- API errors: Confirm your API key is valid and not rate-limited.

## Attribution

- Weather data: OpenWeatherMap
- Icons: local images in [weather/](weather/)
"# Weather-App" 
# Weather-App
