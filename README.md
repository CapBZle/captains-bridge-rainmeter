# ⚓ Captain's Bridge

A moonlit pirate galleon for [Rainmeter](https://www.rainmeter.net/) that sails on your PC's vitals.
It floats on a transparent background, and every part of the ship is a live sensor read from [HWiNFO64](https://www.hwinfo.com/).

## What each part of the ship shows

| Ship part | Sensor | What it does |
|---|---|---|
| 📦 Cargo crates | RAM % | Crates fill the hold; they turn red when it's nearly full |
| ☸️ Ship's wheel | CPU load % | Spins faster the busier the CPU is |
| 🏃 Deck crew | CPU load | 1 sailor per 12.5% load, running faster as load rises |
| 🔥 Iron boiler | CPU temperature | Firebox glows hotter, smoke thickens, pressure gauge climbs |
| 🛢️ Powder kegs | CPU package power (W) | Kegs light up with sparking fuses as the watts rise |
| ⛵ Sails | Overall workload (or fan RPM if available) | Billow harder as the PC works harder |
| 💣 Cannons and gunports | GPU load % | More of them fire as load climbs |
| 🔫 Bronze bow cannon | GPU temperature | Barrel goes from bronze to orange to red-hot; two gunners call out the temperature |
| 🏮 Porthole lanterns | Battery charge | Fewer lit as the battery drains; the last one flickers red below 20% |
| ⚓ Anchor | Charge rate | Drops while charging (green watts), weighed on battery (amber) |
| ☠️ Flag and hull | Thermal throttling | Flag turns red, hull outline flashes |

The whole ship rocks on the waves, harder as temperatures climb and stormy when the CPU throttles.

## Install

1. Install [Rainmeter](https://www.rainmeter.net/) and [HWiNFO64](https://www.hwinfo.com/download/).
2. Download the `.rmskin` from [Releases](../../releases) and double-click it.
3. In HWiNFO (Sensors-only): ⚙️ → **HWiNFO Gadget** → tick **Enable reporting to Gadget**, then tick **Report value in Gadget** for:
   - Physical Memory Load
   - Total CPU Usage
   - CPU Package (temperature)
   - CPU Package Power
   - GPU D3D Usage
   - GPU Temperature
   - Package/Ring Thermal Throttling
   - Charge Level
   - Charge Rate
   - optional: your fan sensor (e.g. "CPU Fan")
4. Tip: in HWiNFO's General tab, tick **Auto Start** and **Minimize Sensors on Startup** so the ship always has power.

A "?" next to a number means that sensor wasn't found. Right-click the ship → **Edit settings** and type the sensor's name exactly as HWiNFO shows it.
Right-click → **Show sensor index finder** lists everything HWiNFO is sharing.

## How it works

- Reads HWiNFO's free Gadget registry output (`HKCU\Software\HWiNFO64\VSB`); no HWiNFO Pro or plugin needed.
- Sensors are matched by **name**, not index, so it doesn't break when HWiNFO renumbers them.
- Handles comma decimal separators (non-English Windows).
- Animated with Shape meters and one Lua script at about 10 fps; sensors are read once a second.

Tested on a Lenovo Yoga Pro 7 14IRH8 (i7-13700H), Windows 11.

Made by Akbar Ganatra.
