# ERO: Eco-Transport Route Optimizer

A web app that maps travel routes with Google Maps and estimates how much CO2 a trip saves when you bike instead of drive.

Built January to March 2025 with HTML, CSS, and JavaScript.

## What it does

- Enter a starting point and a destination
- Choose driving, biking, or bus (public transit)
- Optionally pick a date and time, and mark it as a departure or arrival time
- See the route drawn on a map, along with travel time, distance, and estimated arrival time
- For bike routes, see an estimate of the CO2 saved compared with driving the same distance

## How it works

| File | Purpose |
|---|---|
| `one.html` | Main page: input boxes, mode buttons, map, and results area. Loads the Google Maps JavaScript API. |
| `script.js` | Creates the map (centered on Los Angeles), sends a route request to Google's Directions Service for the selected mode, draws the route, and calculates the results shown below the map. |
| `styles.css` | Layout, colors, and header animation. |
| `about.html` | Explains why the app does not avoid highways or tolls when planning driving routes. |

Google services used: Maps JavaScript API and its Directions Service.

## How the CO2 estimate works

CO2 saved (grams) = route distance in miles × 411

411 grams per mile is an approximate figure for the CO2 emitted by an average gasoline passenger car. The estimate assumes the bike trip replaces a car trip of the same distance with one person in the car. It is a rough illustration, not a full emissions model: it does not account for vehicle type, traffic, or differences between the biking and driving routes.

## Known limitations

- Departure times are applied to driving routes only; transit routes are requested for the current time.
- In arrival-time mode, the app shows the arrival time you entered but does not calculate when to leave.
- The app requests one route for the selected mode. It does not compare modes side by side.
- There is no walking mode.

## Running it locally

1. Create a Google Maps Platform API key in a Google Cloud project with billing enabled, and turn on the **Maps JavaScript API** and **Directions API (Legacy)**.
2. Restrict the key to `http://localhost:8000/*` and to those two APIs.
3. In `one.html`, replace `YOUR_API_KEY_HERE` with your key. Do not commit a real key to a public repository.
4. From the project folder, start a local server:
   - Windows: `py -m http.server 8000`
   - Mac/Linux: `python3 -m http.server 8000`
5. Open `http://localhost:8000/one.html` in a browser.

Note: Google moved the Directions Service to "Legacy" status in March 2025, and new Cloud projects may not be able to turn it on. A future version would need to use Google's newer Routes API.

## Project status

The app is not currently deployed. The code is kept as originally written, apart from removing the API key.
