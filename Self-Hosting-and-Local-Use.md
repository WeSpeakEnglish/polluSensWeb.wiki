# Self-Hosting and Local Use

polluSensWeb is a static web app: `index.html`, `pollusensweb.js`, `styles.css` and the bundled Chart.js in `libs/`. Any static web server works.

## Run locally (no server)

1. Download a release archive or `git clone https://github.com/WeSpeakEnglish/polluSensWeb.git`.
2. Open `index.html` in a supported browser.
3. The default sensor list is fetched from GitHub. If you are offline, load `sensors.json` from the folder using **Custom JSON Sensor Configuration**.

## Self-host on your own server

1. Copy the repository files to your web server (HTTPS is recommended — Web Serial requires a secure context; `localhost` also counts).
2. Edit the constants at the very top of `pollusensweb.js`:

   ```js
   const DEFAULT_SENSOR_LIST = "https://your.server/path/sensors.json";
   const PROXY_URL = "https://your.server/path/proxy.php";
   ```

   | Constant | Purpose |
   |---|---|
   | `DEFAULT_SENSOR_LIST` | Where the sensor dropdown is loaded from. Point it at your own `sensors.json` to ship custom sensors by default. |
   | `PROXY_URL` | CORS proxy used for [Webhooks](Webhooks). Receives the target as `?url=<encoded URL>` and must forward method, headers and body. |

3. If you don't use webhooks, you can leave `PROXY_URL` unchanged or point it at nothing.

> The proxy script itself is not included in this repository; you need to provide your own. Keep it restricted (allowed target hosts, rate limiting) so it can't be abused as an open proxy.

## GitHub Pages

Forking the repository and enabling GitHub Pages (Settings → Pages → deploy from `main`) gives you your own hosted copy. Update `DEFAULT_SENSOR_LIST` if you want it to read your fork's `sensors.json`.
