# ☀️ SolarSense

Smart solar monitor that forecasts weather and decides which appliances get power, to save solar energy.

## Deploy (free)
1. Create a new GitHub repo (e.g. `solarsense`) and upload `index.html` and `README.md`.
2. Go to vercel.com → **Add New → Project** → import the repo.
3. Framework: **Other**. Leave build settings empty → **Deploy**.
4. Every `git push` auto-updates your live site.

## Connect a real inverter
Replace the demo power values in `tick()` with a fetch to your inverter or cloud API (Growatt, Solis, Huawei FusionSolar, or an ESP32 with a current sensor).
