## Weather Plus 1.1 — Faster startup and lighter updates

Weather Plus can now show your last saved forecast while it fetches fresh data. In our Cinnamon reload tests, the temperature and first forecast day were available **46% sooner with a warm cache** and **29% sooner without one**.

### What's new

- **Local forecast cache.** Weather Plus saves the latest successful forecast and location in a private file on your computer. By default, it uses saved data up to 60 minutes old. Disabling the cache removes the saved copy.
- **Delayed network requests.** When a valid forecast is available, Weather Plus waits 5 seconds before requesting fresh data. Otherwise, it starts immediately. Choose **Refresh now** to skip the delay.
- **Connection failure handling.** If an update fails, the previous forecast stays on screen with a warning and its original timestamp.
- **New Performance tab.** Open **Configure → Performance** to change the cache age, startup delay and how Weather Plus handles failed updates.

### Performance results

Weather Plus now loads only the selected weather service, keeps icon metadata in memory and reuses unchanged icons and forecast values.

| Measurement | 1.0 | 1.1 | Change |
| --- | ---: | ---: | ---: |
| Cinnamon desklet load time without cache | 60 ms | 20 ms | 67% less time |
| Temperature and first day available without cache | 136.3 ms | 96.8 ms | 29% less time |
| Temperature and first day available with cache enabled in 1.1 | 136.3 ms | 73.9 ms | 46% less time |
| Synchronous display processing per refresh | 3.820 ms | 0.094 ms | 98% less time |
| Forecast passes per refresh | 2 | 1 | 50% fewer |
| Icon requests when weather was unchanged | 12 | 0 | All avoided |
| Total manual refresh time including network | 31.7 ms | 32.8 ms | +1.1 ms |

The main gains were earlier access to the forecast and less work during updates. Total refresh time, including the network request, remained roughly the same.

*Results are medians from five reloads per configuration and five manual refreshes per version in one Cinnamon session, using Open-Meteo, a five-day forecast and a 385 × 170 px desklet. Reload timings measure when the labels contained data, excluding full desktop login and final screen painting. Weather conditions stayed unchanged during refresh tests. Results may vary by system and network.*

### Installation and upgrade

Download **WeatherPlus.zip** from the release assets and extract it into `~/.local/share/cinnamon/desklets/`. If upgrading, replace the existing `weather@nard` files. Your settings are preserved. Sign out and back in if Cinnamon still shows the previous version.
