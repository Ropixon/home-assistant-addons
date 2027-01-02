# Ropixon LoRa Gateway

This app turns a Ropixon USB LoRa dongle into a gateway for Ropixon wireless
sensors (for example the TH10 temperature and humidity sensor). Each paired
sensor appears in Home Assistant as its own device, with its measurements,
battery voltage and signal quality, ready for dashboards, history and
automations.

Everything stays local: the sensors talk by radio to the dongle, the app
decrypts their messages and hands the values to Home Assistant over MQTT. No
cloud account is needed.

> The app is experimental. Settings and paired sensors are kept across updates,
> but expect rough edges and report what you find.

## What you need

- **Home Assistant OS** on a 64-bit computer (Raspberry Pi 3B or newer with a
  64-bit system, or a PC).
- A **Ropixon USB LoRa dongle**, plugged into the Home Assistant computer. A
  plain USB-to-serial adapter is not enough.
- An **MQTT broker** and the Home Assistant **MQTT** integration connected to
  it. If you do not have one yet, install the **Mosquitto broker** app and
  accept the MQTT integration Home Assistant offers afterwards.
- One or more **Ropixon sensors**.

## Installation

1. **Settings → Apps (Add-ons) → store → ⋮ → Repositories**, add
   `https://github.com/Ropixon/home-assistant-addons` and close the dialog.
2. Find **Ropixon LoRa Gateway** in the store and press **Install**. Home
   Assistant downloads a ready-made image; nothing is compiled on your device.
3. Open the app's **Configuration** tab and fill in the MQTT login (see
   [Configuration](#configuration)). With the Mosquitto app the host stays
   `core-mosquitto` and the port `1883`; create a separate Home Assistant user
   for the gateway (not an administrator, and not named `homeassistant` or
   `addons`) and enter its name and password.
4. Turn on **Show in sidebar** and **Watchdog**, then press **Start**.
5. Open **RopixNet** in the sidebar.

Updates arrive the same way as for other apps: **Update** on the app page.

## First start: creating the network

On the first start the RopixNet panel walks you through four steps:

1. **Connection.** The app looks for the dongle by itself; you do not need to
   know any port. When it says *Compatible dongle ready*, continue. If it finds
   nothing, check that the dongle is plugged in and press **Search for the
   dongle again**.
2. **Radio network.** Keep **Recommended settings** unless you have a specific
   reason to choose the frequency and radio parameters yourself.
3. **Acknowledgement.** Keep **Acknowledge every message** (recommended): the
   sensor then knows when a measurement did not arrive and sends it again.
4. **Finish.** Review the summary and press **Create and save the network**.

The network is saved in the gateway and survives restarts and updates. Its
radio settings cannot be changed later; only the whole network can be replaced,
with all sensors paired again (see [Replacing the network](#replacing-the-network)).
The recommended settings are therefore the safe choice.

## Adding sensors

1. In the panel press **＋ Add sensor**. Keep **Nearby pairing** (the default),
   then press **Start pairing**.
2. Hold the button on the sensor for about **3 seconds** until its LED starts
   flashing rapidly, then release it. Keep the sensor close to the gateway
   while pairing.
3. After a few seconds the sensor appears under *Newly paired* and as a new
   device in Home Assistant.

You can pair more sensors one after another while pairing is active. When you
are done, press **Stop pairing** (or let the time run out).

To pair a sensor farther away, choose **Remote pairing** before starting.
This removes the signal-strength restriction for that window. The mode cannot
be changed while pairing is active; stop pairing first. When the window ends,
the panel returns to **Nearby pairing**. This choice is only in the panel,
not in the app's Configuration tab.

**Which sensor is which?** Briefly press the button on a paired sensor: its
card in the panel lights up and scrolls into view. Give it a name there (for
example *Cellar*); the name is also used for the device in Home Assistant.

## The sensor card

**Sensors and their settings** in the panel has one card per sensor:

- **Name and ID.** The ID is the sensor's unique 16-character identifier; it
  can be selected and copied.
- **Measurements** with the time of the last contact.
- **Signal**: receive quality at the gateway (0–100 % and bars) and signal
  strength in dBm. One or two bars mean a weak link: try moving the gateway or
  the sensor.
- **Connection state**, shown only when something is wrong. *The sensor is
  connecting* is normal for a few seconds after a restart. *Not connected* means
  the sensor could not reconnect; the message says why. The values shown are
  then from the last report.

### Settings

Each card has a settings form:

- **Report at least every**: the sensor sends its values at least this often,
  even when nothing changes.
- **Changes**: for each measurement, report early when it changes by at least
  the given amount.
- **Check in every**: the longest time without contact. A sensor is shown
  *Offline* after three missed check-ins. Longer intervals save battery but
  new settings reach the sensor later.

Intervals are set in whole seconds. **Check in every** can be 30 s to 24 h.

Changed fields are only a draft until you press **Apply changes**. Sensors
sleep most of the time, so a change is delivered at the sensor's next contact;
the card shows when the sensor has confirmed it. **Discard changes** drops the
draft, **Factory defaults** fills in the factory values for you to review.

The same settings are also available as entities on the sensor's device page
in Home Assistant.

## Removing a sensor

Press **Remove sensor…** at the bottom of its card and confirm. The gateway
forgets the sensor and Home Assistant removes its device. To use the sensor
again, pair it again (here or with another gateway).

## Replacing the network

Only when you want to start again with different radio settings: in the panel,
**Replace the network…** under *The network is set up*. Type the confirmation
word and press **Replace the network**. All sensors are removed (as if you
removed each one), their devices disappear from Home Assistant and the
installation wizard starts again. Then pair every sensor again with a long
press of its button. A sensor gets its entities back, but its name and
settings have to be set again. The gateway itself stays the same device in
Home Assistant.

## Configuration

The app's **Configuration** tab. Restart the app after a change. None of these
options changes the radio network, so they are safe to change at any time.

| Option | Meaning |
|---|---|
| `mqtt_host`, `mqtt_port` | the MQTT broker; `core-mosquitto` and `1883` for the Mosquitto app |
| `mqtt_username`, `mqtt_password` | the broker login for the gateway |
| `mqtt_tls` | encrypted connection to the broker (only for a broker set up for TLS) |
| `serial_port` | `auto` finds the dongle by itself; leave it |
| `max_sensors` | how many sensors the gateway accepts (up to 256) |
| `sensor_stale_seconds` | `0` (automatic): offline after three missed check-ins. Or a fixed number of seconds |
| `compare_second_dongle` | reception test with a second dongle, see below; off for normal use |
| **⚠ Reset a damaged gateway** (`start_as_new_gateway`) | only if the app does not start because the gateway database is damaged, see below: a new gateway starts and all sensors must be paired again. With a healthy database it does nothing |

The radio network (region, channel, acknowledgement) is not here: it is chosen
in the panel's wizard and saved in the gateway.

### Reception test with a second dongle

Shows whether a second dongle would hear the sensors better. The gateway keeps
running on the first dongle; the second one only listens and never transmits.

1. Plug in the second dongle, turn on `compare_second_dongle` and restart the app.
2. Open the panel and choose **Dongle comparison**.

For every paired sensor the page shows the average RSSI and SNR of both dongles,
how many packets each of them received and how many only one of them heard. The
packets heard only by the second dongle are its real benefit; a small RSSI
difference can come from the dongles themselves. After moving an antenna choose
**Start again**. The counts are also cleared when the app restarts.

## Your data, backups and reinstalling

The gateway keeps everything (its identity and keys, the paired sensors, their
names and settings) in one database in the app's configuration folder, which
is part of Home Assistant backups.

- **Update**: nothing changes.
- **Uninstall and install again**: the gateway, sensors and devices stay as they
  were, unless you tick the option to delete the app's data when uninstalling.
- **Starting from scratch**: uninstall with the app's data deleted. All sensors
  then have to be paired again. Old gateway devices left in Home Assistant can
  be cleaned up in the panel under **Old entries in Home Assistant**.

The database contains the keys of your sensors. Treat Home Assistant backups and
the *addon_configs* share accordingly.

## Troubleshooting

**The panel says *No compatible dongle found*.** Check that the dongle is
plugged into the Home Assistant computer (not into a USB hub without power),
then press **Search for the dongle again**. If you unplugged and replugged it,
or plugged in another dongle instead, the gateway picks it up by itself within
about ten seconds. With two or more dongles plugged in, choose one in the panel.

**The panel says *Gateway unreachable*.** The app is not running or is
restarting. Check the app's **Log** tab.

**Sensors do not appear in Home Assistant.** The MQTT login is missing or
wrong. The app's log shows `MQTT connected` when it works. Check the
Configuration tab and that the MQTT integration is set up.

**A sensor does not pair.** Make sure pairing is active in the panel, the
sensor is close to the gateway and its LED flashes rapidly after the long
press. If its battery is weak, replace it.

**A sensor is *Offline* or *Not connected*.** It may be out of range, its
battery may be flat, or it was paired with another gateway. Briefly press its
button: a connected sensor in range reports at once and its card lights up. If the card says the gateway refused
the sensor's verification, remove the sensor and pair it again.

**The app does not start after a crash and the log mentions a damaged
database.** Restore the app from a Home Assistant backup. If there is none,
turn on **⚠ Reset a damaged gateway** and restart: the damaged file is kept aside and
a new gateway starts, and all sensors must be paired again.

## More information

Use a separate MQTT login for the gateway and for other devices. If you share
the broker with other applications, configure topic permissions to protect
commands, sensor readings and Home Assistant discovery. A tested Mosquitto
example and deployment instructions are in the source documentation,
`docs/gateway/MANAGEMENT_SECURITY.md`. MQTT access by itself does not identify
which Home Assistant user pressed a button. Remove sensors in the gateway panel,
where removal asks for confirmation.

The MQTT entities on the gateway and sensor device pages can be used in your
own dashboards and automations. A technical reference (MQTT topics, dashboard
examples, how the signal quality is computed) is kept with the project's
source code, `docs/gateway/HOME_ASSISTANT_REFERENCE.md`.
