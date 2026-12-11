# Ipil Nail Studio & Supply Operations Log

**Live App:** https://ipil-nail-studio-dashboard.vercel.app/

## Question Answered
How do Ipil's 7-day humidity, rainfall, and UV index affect studio vs. home-service scheduling, and how have nail-supply import exchange rates (CNY, KRW, USD, JPY to PHP) moved over the past 30 days?

## Public APIs Used
1. **Open-Meteo Weather & UV Forecast API** (Keyless, CORS-enabled, hourly forecast locked to Ipil, Zamboanga Sibugay at `7.78°N, 122.59°E`)
   - Example URL: `https://api.open-meteo.com/v1/forecast?latitude=7.78&longitude=122.59&hourly=relative_humidity_2m,precipitation,uv_index&timezone=Asia/Manila`
2. **Frankfurter Foreign Exchange Rates API** (Keyless, CORS-enabled, daily reference exchange rates to PHP)
   - Example URL: `https://api.frankfurter.dev/v1/2026-11-11..?base=CNY&symbols=PHP`

## Chart Selection Rationale
- **Chart 1 (Ipil Hourly Relative Humidity Line + Precipitation Bars, Dual Y-Axes):** Relative humidity (%) is a continuous quantitative attribute best encoded via position along a connected line to identify high-moisture hours needing extra nail-plate dehydration, whereas hourly precipitation (mm) is a discrete accumulation per hour best encoded via bar length to gauge home-service travel risk. Separate left and right Y-axes prevent millimeter rainfall bars from being squashed by the 0–100% humidity scale.
- **Chart 2 (Ipil Hourly UV Index Line Chart):** UV index is a continuous quantitative measure over time, so vertical position along a connected line clearly highlights peak midday UV exposure hours for client hand-care protection.
- **Chart 3 (30-Day Supplier Import Exchange Rate Line Chart):** Currency exchange rates (₱ per foreign currency unit) are continuous quantitative values over trading days; plotting a line with a non-zero Y-axis baseline uses vertical position to make small peso fluctuations readable when timing nail-supply restocks.