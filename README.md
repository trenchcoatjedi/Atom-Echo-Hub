# Atom-Echo-Hub

ESPHome configuration for an M5Stack Atom Echo with an addressable LED strip, an HC-SR501 motion sensor, an OLED status display and voice assistant features. It uses Home Assistant for time, temperature and weather condition data. A bill of materials, wiring schema and 3D printable housing is also provided.

## Media
<table>
  <tr>
    <td><img src="front.jpg" alt="Back View" width="400"></td>
    <td><img src="hub.gif" alt="In Action"></td>
    <td><img src="back.jpg" alt="Front View" width="400"></td>
  </tr>
</table>

## Bill of Materials

| Component | Function |
|---|---|
| [M5Stack Atom Echo](https://shop.m5stack.com/products/atom-echo-smart-speaker-dev-kit) | Runs the ESPHome node and provides the physical button, integrated addressable LED, microphone, and speaker. Can be used as a Home Assistant Speaker|
| [WS2818 addressable LED strip](https://shop.pimoroni.com/en-us/products/flexible-rgb-led-strip-neopixel-ws2812-sk6812-compatible?variant=30260032045139)| WS2812-compatible strip; configured for 10 LEDs by default. Displays selectable effects and event feedback. Usable as a light in Home Assistant|
| [HC-SR501 motion sensor](https://www.pishop.us/product/hc-sr501-pyroelectric-infrared-pir-motion-sensor-detector-module/) |  Motion can activate the lights and screen when motion-activated mode is enabled and night mode is off. Can also be used as a motion sensor in Home Assistant|
| [SSD1306 128x32 OLED display](https://www.addicore.com/products/oled-display-128x32-0-91in-monochrome)| Connected over I²C; shows time, temperature, weather, connection, voice-assistant or other statuses. |

Optional:
- [GROVE / HY2.0-4P Female Connector to Dupont Female Cable](https://www.alibaba.com/product-detail/Grove2Dupont-HY2-0-4P-to-2_1601673241582.html) (Not explicity required but greatly simplifies wiring)
- [USB-C power connector with clear plastic housing that fits in back cover wiring cutout](https://www.amazon.com/DWEII-Chassis-Waterproof-Extension-Connector/dp/B0FS1F9RQ7?th=1) 

>Links are for reference only. This is not an endorsement of any retailer or product

## Build

| Connection | Origin | Connects to | Notes |
|---|---|---|---|
| Motion signal | GPIO25 | HC-SR501 `OUT` Pin | Configured as the motion sensor input. |
| LED data | GPIO21 | WS2812 `DIN` Pin | Addressable LED Data |
| Display SDA | GPIO32 from GROVE / HY2.0-4P connector | SSD1306 `SDA` Pin | I²C data line |
| Display SCL | GPIO26 from GROVE / HY2.0-4P connector | SSD1306 `SCL` Pin | I²C clock line |
| Display power | 5V from GROVE / HY2.0-4P connector  | SSD1306 `VCC` Pin | |
| Display ground | GND from GROVE / HY2.0-4P connector | SSD1306 `GND` Pin | |
| 5V Power | USB-C 5V power wire | Atom Echo `5V` pin, HC-SR501 `VCC` Pin and WS2812 `+5V` Pin | |
| Ground | USB-C Ground wire | Atom Echo `GND` pin, HC-SR501 `GND` Pin and WS2812 `GND` Pin | |

## Substitutions

Before compiling and flashing, change the placeholder substitutions in the YAML and set up Wi-Fi credentials in ESPHome’s `secrets.yaml`.

| Substitution | Purpose |
|---|---|
| `num_leds` | Number of LEDs in the strip. Required for proper addressing. |
| `ha_temp` | A Home Assistant temperature entity that will display on the screen. This is piped to a text sensor as a string and will be in whatever unit (C/F) that Home Assistant is configured for. The text sensor is internal so it will not create a duplicate entity in Home Assistant. |
| `ha_cond` | A Home Assistant weather-condition entity to display the corresponding weather condition icon on the screen. The text sensor is internal so it will not create a duplicate entity in Home Assistant. |
| `effect` | Initial LED strip effect. Options are None, Slow Pulse, Fast Pulse, Rainbow, Scan, Random Colors, Twinkle, Fireworks, Code Red, Sleigh Ride, Candle Flicker, Dreamy, Police, Dreamy Traveling |

The configuration defines a fallback access point named `Atom Echo Hub Fallback Wifi` if no Wi-Fi credentials are provided.


## Activity indicators

The Hub uses the LED strip and the integrated Atom Echo LED for some connection and voice-assistant events. The OLED screen also displays status text or graphics. Indicators are temporary and the previous LED strip state is restored after events terminate. Wi-Fi and API status lighting effects are disabled by night mode. If there is a change to Wi-Fi or API status during night mode, the indicators will trigger when night mode ends.

| Activity | LED strip | Atom Echo LED | OLED Display |
|---|---|---|---|
| Booting/Searching for Wi-Fi Connection | `Scan`, white color | `Slow Pulse`, white color | OLED shows "BOOTING" with progress bar |
| Wi-Fi connects for the first time | Uses the configured initial effect (`Dreamy` by default); the configuration saves the strip state. | Sets the idle LED state (soft white). | OLED briefly shows Wi-Fi connected page, then returns to the time page. |
| Wi-Fi disconnects after a successful connection | `Slow Pulse`, orange/amber color. | `Slow Pulse`, orange/amber color. | OLED shows the Wi-Fi disconnected page until reconnected. |
| Wi-Fi connected but API not connected | No effect assigned. | No effect assigned. | OLED shows "WAITING FOR API" |
| API client connects | Restores the last LED strip state; no new strip color/effect is specified for this event. | Sets the idle LED state (soft white). | OLED shows API connected, then returns to the time page. |
| API client disconnects while Wi-Fi is connected | `Slow Pulse`, yellow color. | `Slow Pulse`, yellow color. | OLED shows “NO API”; wake-word handling is stopped until reconnected. |
| Voice assistant listening | `Slow Pulse`, blue color. | `Slow Pulse`, blue color. | OLED shows the listening animation. |
| Speech detection ends / processing begins | `Fast Pulse`, blue color. | `Fast Pulse`, blue color | OLED shows the thinking animation. |
| Announcement audio is playing | `Rainbow` | `Rainbow Cycle` | OLED shows the responding animation. |
| Voice assistant activity ends | Restores the last LED strip state. | Reset to the idle LED state (soft white) | OLED returns to the time page. |
| Voice assistant error | `Code Red` effect | Solid red color | OLED shows error animation. |
| Configurable Button Action Changed | No effect assigned. | `Fast Pulse`, white for 1.5 seconds | No change to display. |

## Switches
There are user exposed switches with functions that effect the device behavior configurable from Home Assistant.

| Switch | Default state | Function |
|---|---|---|
| Lights Off Timer | Off | Enables or disables the lights off countdown. When enabled, the timer turns off the lights and screen after the configured **Light Timer Delay**. |
| Motion Activated Mode | On | Allows motion to turn on the screen and lights when night mode is off. If Lights Off Timer is enabled, lights and screen will turn off after the configured **Light Timer Delay** instead of when motion keep time expires. |
| Activate Night Mode Now | Off | Starts night mode immediately. Night mode turns off the lights and screen, stops wake-word listening, and ends after the configured **Night Mode Duration**. |
| Activate Night Mode at Scheduled Time | Off | Enables or disables automatic night-mode activation at the configured **Scheduled Start Time**. |
| OLED Screen | On | Enables or disables the OLED display. |
| Voice Assistant| On | Enables or disables voice assistant and wake word detection. Onboard LED is off when voice assistant is disabled. |

## Button Actions

Single-, double-, and triple-presses of the M5Stack Atom Echo button have configurable actions that are set in Home Assistant using **Button 1 Press Action**, **Button 2 Presses Action**, and **Button 3 Presses Action** selects. The available choices are the same for each press count. If the timer is ringing, a single press will silence the timer. If an action set to Disabled, button press(es) will do nothing. Button press actions still fire when night mode is active.

| Configurable action | Toggle LED Strip; Toggle Onboard LED; Toggle Screen; Toggle Lights and Screen; Next LED Strip Effect; Toggle Motion Mode; Activate Voice Assistant*; Toggle Voice Assistant, Toggle Night Mode, Toggle Entity 1, Toggle Entity 2, Toggle Entity 3, Disabled |
|---|---|

* Activate Voice Assistant requires the Voice Assistant switch to be turned on.

**Home Assistant action permission must be enabled for Toggle Entity actions to work.** To enable, go to Home Assistant Settings->Integrations->ESPHome then click the gear next to the device and tick the "Allow the device to performe Home Assistant Actions box (see image).<br>
<p align="center">
    <img src="enable_actions.png" width="400">
</p><br>

There are two fixed actions that apply when the button is held down for specified times.
| Input | Function | Action |
|---|---|---|
| Hold for at least 5 seconds | Reboot | OLED will display "REBOOT" and LED Strip and Atom Echo LED will show `Fast Pulse` effect with dark orange color. |
| Hold for at least 10 seconds | Factory Reset | OLED will display "RESET" and LED Strip and Atom Echo LED will show `Fast Pulse` effect with red color. | 

The press-count actions use click timing, while the long holds are separate handlers. A factory reset wipes the device including Wi-Fi credentials to defaults, so use it only when intended.

## Configurable Entities

If one or more Atom Echo button action selects are set to one of the "Toggle Entity" option, the entities must be specified in the input text fields in Home Assistant domian.entity format (such as light.kitchen). The domain.entity entered in the text box must correspond to an actual Home Assistant entity otherwise nothing will happen when the button action is triggered. Up to three entities can be set. The table below outlines the entities that can be targeted and possible caveats.

| Entity Type | Caveats |
|---|---|
| `light`, `switch`, `fan`, `humidifier`, `media_player`, `vacuum`, `valve`, `water_heater`, `remote`, `camera`, `siren`, `schedule` and `input_boolean` | will toggle on or off depending on current state |
| `climate` and `cover` | integration and device dependent; may not work with all entities | 
| `script` | starts or stops a running script | 
| `automation` | enable or disable automation but **will not trigger** the automation |
| `scene` | activate scene only | 
| `button` | press action only (since buttons are stateless) | 
| `group` | can enable or disable certain groups |

## Configurable Timings

Several timings are configurable in Home Assistant through input numbers.

| Input number | Default | Range | Step | Purpose/Notes |
|---|---:|---:|---:|---|
| Motion Keep Time | 30 sec | 0–3600 sec | 1 sec | Sets the ESPHome delayed-off filter interval for the motion binary sensor. A **Motion Keep Time** of 0 seconds disables the delayed-off filter entirely and motion keep time behavior defaults to the hardware settings of the HC-SR501's jumper and potentiometer.|
| Light Timer Delay | 30 min | 1–1440 min | 1 min | Sets how long before the light off timer turns the lights off. |
| Night Mode Duration | 7.75 hrs | 1–24 hrs | 0.25 hr | Sets how long night mode remains active once initiated. If changed while night mode is active, night mode must end or be turned off for the new value to take effect. |
| Night Mode Scheduled Start Time | 2230 (10:30 PM) | 0–2359 | 1 | Sets the scheduled night-mode start time in 24-hour `HHMM` format. Leading zeros are not necessary and ignored if used (eg. 7 = 0007 = 12:07 AM). |

## Motion and Automatic Behavior

| Trigger | Behavior |
|---|---|
| Motion detected | If **Motion Activated Mode** is on and night mode is off, the device turns on the lights and screen. If Light Off Timer is turned on, lights and screen will turn off after the specified time period |
| Motion clears | The sensor’s delayed-off interval is configurable through the **Motion Keep Time** input number (default 30 seconds). If Light Off Timer is turned off, the motion handling sequence then turns off the screen and lights. |
| Scheduled night-mode time | Enters night mode if **Activate Night Mode at Scheduled Time** is enabled and the configured start time matches. |
| Wi-Fi, API, or voice-assistant activity | The OLED and lights show status indications; the previous LED strip state is restored after event ends. |

## LED effects

A number of effects are included for the addressable LED strip.

| Effect | Meaning / appearance |
|---|---|
| Slow Pulse | Slowly fades brightness up and down. |
| Fast Pulse | Rapidly pulses brightness. |
| Rainbow | Cycles rainbow colors across the strip. |
| Scan | Displays a moving scan-style light. |
| Random Colors | Fades to randomly selected colors. |
| Twinkle | Adds random sparkling points of light. |
| Fireworks | Shows random colored spark-like bursts. |
| Code Red | Blinks the strip red on and off. |
| Sleigh Ride | Cycles red, green, and white. |
| Candle Flicker | Varies the pixels to imitate flickering candle light. |
| Dreamy | Slowly fades between changing pastel colors and brightness. |
| Dreamy Traveling | Moves soft pastel color changes along the strip. |
| Police | Alternates red and blue. |

Three effects are included for the integrated Atom Echo LED
| Effect | Meaning / appearance |
|---|---|
| Slow Pulse | Slowly fades brightness up and down. |
| Fast Pulse | Rapidly pulses brightness
| Rainbow Cycle | Cycles the LED through rainbow colors. |

Some effects are applied temporarily for events; the configuration saves and restores the LED strip’s previous state around events.

## Notes

- The YAML specifies ESPHome minimum version `2026.11.0` and the ESP-IDF framework.
- Time can be displayed on the screen in 24 hour or AM/PM formats using a select in Home Assistant. If AM/PM is selected, the screen does not display AM or PM after the time.
- Night mode overrides Motion Activated mode. The lights and screen can be manually turned on while in night mode however.
- This is a large ESPHome project that uses most of the flash. Adding additional memory-intensive ESPHome components such as bluetooth proxy is not possible.
- The housing was sliced in OrcaSlicer and printed with Anycubic Clear PLA. The print settings use the Octagonal Spiral pattern for the top and bottom surfaces as well as the 100% infill. Supports are recommended for the main body.

## Credits

- The voice assistant code is nearly entirely derived from the official [ESPHome Wake Word Voice Assistant Project](https://github.com/esphome/wake-word-voice-assistants/blob/main/m5stack-atom-echo/m5stack-atom-echo.yaml)

- The housing is a remix of [this project](https://makerworld.com/en/models/2063557-frame-for-m5stack-atom-echo#profileId-2228227).

## License

MIT License
