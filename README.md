# Weather Plus

Weather Plus is a Cinnamon desktop desklet that shows current conditions and up to seven days of forecasts. Set its width and height once, and it keeps its place on your desktop as the weather changes.

![Weather Plus showing current conditions in Rijswijk and a five-day forecast](screenshots/weather-plus.png)

## Version 1.1

Weather Plus now loads only the selected weather service. It reuses unchanged icons and forecasts, and can display saved weather while the network connects.

## Installation

1. Download **WeatherPlus.zip** from the **Releases** section of this repository.
2. Extract the archive into `~/.local/share/cinnamon/desklets/`. In the file manager, press **Ctrl+H** to show hidden folders.
3. Check that the file `~/.local/share/cinnamon/desklets/weather@nard/desklet.js` exists. Keep the folder name `weather@nard` unchanged.
4. Open **System Settings → Desklets → Manage**, select **Weather Plus** and click **+** to add it to your desktop.

If the desklet does not appear, close and reopen the Desklets window. If necessary, sign out and back in.

## Set your location

Right-click the desklet and choose **Configure → General**. The default service is [Open-Meteo](https://open-meteo.com/). Its non-commercial option works without an API key.

Replace the example coordinates in **Location** with your latitude and longitude, in that order. Use decimal points and separate the coordinates with a comma. For example, enter `52.3676,4.9041` for Amsterdam.

Choose your units, forecast length and refresh interval. To request an immediate update, right-click the desklet and choose **Refresh now**.

## Settings

| Tab | What you can change |
| --- | --- |
| **General** | Weather service, coordinates, forecast language, number of days, refresh interval and units |
| **Display** | Location name, current conditions, daily forecast details and optional update timestamp |
| **Layout** | Width, height, inner padding, current weather column width and icon style |
| **Appearance** | Font, text sizes, colors, transparency, shadows, corners and border |
| **Performance** | Local cache, maximum cache age, startup delay and connection failure handling |

### Performance

- **Enable local cache** is on by default. Each desklet saves its latest successful forecast, including location data, in a private file under `~/.cache/weather@nard/` or the XDG cache directory. Turning the option off removes that instance’s file.
- **Maximum cache age** defaults to 60 minutes. Older forecasts are ignored at startup.
- **Startup delay** defaults to 5 seconds. With a matching cache, the desklet displays saved data first and delays the network request. With no usable cache it requests live data immediately. **Refresh now** bypasses the delay.
- **Keep previous data on connection failure** is on by default. A warning and the original update time appear if a refresh fails. The last successful reading may remain visible beyond the startup cache age.

### Fit the forecast to your desktop

The left column reserves two lines for the current weather description. Hover over a shortened description to read the full text. The forecast sits at the bottom right.

If the last day is cut off, reduce **Current weather width** or **Forecast font size**, show fewer days, or increase **Fixed width**. If the bottom row is cut off, reduce **Inner padding** or increase **Fixed height**.

### Language

The settings are in English. **Forecast language** follows your system language by default, with English as the fallback. You can also select **Dutch** or **English** directly. Both languages are supported for Open-Meteo conditions, day names and wind directions. Other providers may supply their own descriptions.

## Credits and licensing

Weather Plus is maintained by Nard and is based on [Weather by Chris Hastie](https://cinnamon-spices.linuxmint.com/desklets/view/20), originally derived from accudesk by loganj. It uses a separate identifier, so you can keep the original Weather desklet installed.

The desklet code is licensed under the [GNU General Public License, version 3 or later](https://www.gnu.org/licenses/gpl-3.0.html). The bundled icon sets and third-party libraries have their own licenses. See `weather@nard/help.html` in the release archive for credits and license details.
