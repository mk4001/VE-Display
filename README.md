# VE-Display

VE-Display is an iOS, Apple CarPlay and Apple Watch app for monitoring Victron Energy devices through Bluetooth Low Energy, built for campers and RVs.

https://apps.apple.com/it/app/ve-display/id6781215472?l=en-GB

The app reads Victron BLE Instant Readout data locally on the iPhone, decodes the encrypted manufacturer data, and presents the most relevant electrical values on the phone, in CarPlay, on the Home Screen, in Lock Screen/Dynamic Island Live Activities, and on Apple Watch. For the SmartShunt specifically, an optional background Bluetooth (GATT) connection keeps data live even while the iPhone's screen is locked.

> This project is independent and is not affiliated with, endorsed by, or sponsored by Victron Energy.

## Features

- Victron BLE Instant Readout decoding.
- Local AES-CTR decoding using user-provided Victron advertisement keys.
- No cloud service, no account, no external server.
- Automatic BLE scan at app launch.
- Manual start/stop scan control.
- Configurable advertisement keys from the iPhone app.
- Device list with automatic removal of stale BLE devices.
- Apple CarPlay list view with device-type icons, large device names, and a rolling two-value display per row.
- A green/red dot on each CarPlay device icon shows whether its reading is live or a cached fallback.
- Apple CarPlay voice announcements when a device is selected, in 5 languages — or turned off entirely while still showing values on screen and answering Siri.
- CarPlay speech routed through the vehicle audio system when available.
- Optional background Bluetooth (GATT) connection to the SmartShunt, keeping CarPlay, widgets and Live Activities updating with the iPhone screen locked.
- Home Screen, CarPlay and iPhone StandBy widgets for the SmartShunt, Orion XS and SmartSolar.
- Lock Screen / Dynamic Island Live Activities for the SmartShunt and the SmartSolar.
- A dedicated Apple Watch app, plus a complication for state of charge and voltage.
- In-app Help (searchable) and a What's New screen with the full version history.
- iPhone portrait-only interface.
- Launch splash screen and About screen using the VE-Display app icon.

## Supported Victron Devices

The current implementation supports the Victron Instant Readout record families used by the following devices tested during development:

| Device family | Exact device verified so far | Decoded values |
| --- | --- | --- |
| SmartSolar | Victron SmartSolar MPPT 75/15 | State, charger error, battery voltage, battery current, yield today, PV power, load current |
| SmartShunt | Victron SmartShunt 500A/50mV | Battery voltage, battery current, state of charge, consumed Ah, time-to-go, alarm reason, auxiliary input |
| Smart Battery Sense | Victron Smart Battery Sense | Battery voltage, temperature/auxiliary value when advertised |
| Orion XS | Victron Orion XS 12/12-50A | State, charger error, input voltage, output voltage, input current, output current (estimated), off reason |
| Lynx Smart BMS | Victron Lynx Smart BMS | Battery voltage, current, state of charge, consumed Ah, temperature — new, not yet verified against real hardware in every configuration |
| AC Charger / Smart Charger | Victron Smart IP43 / Smart Charger BLE Instant Readout record | State, charger error, battery voltage, charger current |

The parser also recognizes Victron record type metadata for other Instant Readout families, but the app only displays fields that are currently decoded with confidence. Unknown or not-yet-mapped records are intentionally not converted into guessed values.

## Important Notes About Values

- Smart Charger current may differ from the rounded value shown in VictronConnect. VE-Display displays the value decoded from the BLE Instant Readout packet.
- Orion XS output current is estimated from input power when no confirmed output-current field is available in the payload.
- BLE scanning in the background is limited by iOS. When the iPhone screen is off, iOS heavily throttles Instant Readout advertisement delivery, even with CarPlay active — see Background Updates below for the one device this doesn't apply to.

## How It Works

Victron BLE Instant Readout packets are broadcast as BLE manufacturer data using Victron company ID `0x02E1`.

VE-Display parses the manufacturer data layout as follows:

| Offset | Field |
| --- | --- |
| `0...1` | Victron company ID, little endian: `0x02E1` |
| `2` | Manufacturer record type: `0x10` |
| `3...4` | Product ID, little endian |
| `5` | Readout type |
| `6` | Victron record type |
| `7...8` | Data counter / nonce, little endian |
| `9` | Advertisement key check byte |
| `10...` | AES-CTR encrypted payload |

The encrypted payload starts at byte `10`. The app decrypts it with AES-CTR using the Victron advertisement key and a nonce derived from the data counter.

## Background Updates (SmartShunt)

Instant Readout advertisements are the only data source for every device *except* the SmartShunt, and iOS throttles them heavily once the screen locks. Victron separately publishes a connection-based BLE GATT service for the SmartShunt (voltage, current, state of charge, consumed Ah) that keeps delivering notifications with the screen off. VE-Display can use it, opt-in, for one device at a time:

1. Requires SmartShunt firmware v2.31 or later.
2. In VictronConnect, connect to the SmartShunt → Product info → turn on "Bluetooth GATT" (an experimental feature there) → power-cycle the SmartShunt.
3. On iPhone, forget the SmartShunt's Bluetooth pairing once (Settings → Bluetooth → ⓘ next to the device → Forget This Device) so it re-discovers the new service.
4. In VE-Display, open the menu → Victron keys → turn on "Keep updating with the screen off (GATT)" for that device.

While this is on, VictronConnect can't connect to that same SmartShunt — the two share one Bluetooth connection slot. Time-to-go, alarms and the auxiliary reading still only come from the regular advertisement, so they stop updating while the screen is off even with this turned on.

## Requirements

- iPhone with iOS 26.5 or later, according to the current Xcode project settings.
- Xcode 26.5 or later.
- Bluetooth permission enabled for the app.
- Victron devices with BLE Instant Readout enabled.
- Advertisement key for each Victron device.
- Apple CarPlay entitlement/capability if building and running the CarPlay interface on real hardware.

## Getting the Victron Advertisement Key

Each Victron device has its own advertisement key. VE-Display cannot decode encrypted Instant Readout packets without the correct key.

The path in VictronConnect may vary slightly by app version and product firmware, but the key is normally found from the device information screens:

1. Open VictronConnect.
2. Connect to the Victron device.
3. Open the device settings using the gear icon.
4. Open `Product info`.
5. Look for the Instant Readout / Bluetooth advertisement information.
6. Copy or reveal the `Advertisement key`.
7. Enter the key in VE-Display using the key button on the iPhone app.

Use the key exactly as shown by VictronConnect. It should be a 16-byte key represented as 32 hexadecimal characters.

## Device-Specific Key Setup

Add one key for each physical Victron device:

| Device | VictronConnect path |
| --- | --- |
| SmartSolar MPPT 75/15 | Device -> Settings -> Product info -> Instant Readout / Advertisement key |
| SmartShunt 500A/50mV | Device -> Settings -> Product info -> Instant Readout / Advertisement key |
| Smart Battery Sense | Device -> Settings -> Product info -> Instant Readout / Advertisement key |
| Orion XS 12/12-50A | Device -> Settings -> Product info -> Instant Readout / Advertisement key |
| Lynx Smart BMS | Device -> Settings -> Product info -> Instant Readout / Advertisement key |
| Smart IP43 / Smart Charger | Device -> Settings -> Product info -> Instant Readout / Advertisement key |

The app stores configured keys locally in app preferences. Keys are not transmitted outside the device.

## Using the iPhone App

1. Launch VE-Display.
2. Tap the key button.
3. Add one or more Victron advertisement keys.
4. Return to the main screen.
5. BLE scanning starts automatically.
6. Discovered devices appear in the device list.
7. Stop and restart scanning if needed. Restarting the scan clears the current device list and starts fresh.

## Using CarPlay

1. Install and run VE-Display on the iPhone.
2. Connect the iPhone to CarPlay.
3. Open VE-Display from the CarPlay launcher.
4. Select a discovered Victron device from the CarPlay list.
5. VE-Display announces the selected device values through text-to-speech, unless voice is turned off in the menu.
6. Select the same device again to repeat the announcement.

The CarPlay UI is intentionally compact and low-distraction: large device names, small device-type icons, no RSSI values and no debug clutter. Each row's second line rolls through that device's values two at a time — the same idea as VictronConnect's own CarPlay list — and a dot on the icon shows green for a live reading or red for a cached fallback. The complete visual value list remains available on the iPhone.

Current CarPlay voice announcements include:

| Device | Announced values |
| --- | --- |
| SmartShunt | Battery voltage, current, state of charge, consumed Ah, time-to-go |
| SmartSolar | Battery voltage, solar power, charge current, state |
| Orion XS | Input voltage, output voltage, input/output current, state |
| Smart Battery Sense | Battery voltage, temperature |
| Lynx Smart BMS | Battery voltage, current, state of charge, temperature |
| Smart Charger | Battery voltage, charge current, state |

## Apple Watch

A dedicated Watch app shows the SmartShunt's state of charge on a glanceable gauge, plus every other discovered device in a scrollable list with full detail. A complication on the watch face shows state of charge and voltage without opening the app. The Watch has no Bluetooth hardware of its own for this: it receives data relayed from the iPhone app over WatchConnectivity.

## Widgets & Live Activities

- SmartShunt widget (state of charge, voltage, current, power, consumed Ah, time to go) and Orion XS widget (charging state, input/output values, off reason) — Home Screen, CarPlay or iPhone StandBy.
- SmartSolar widget (PV power, charge state, today's yield, battery voltage/current) — Home Screen, small and medium sizes.
- Live Activities for the SmartShunt and the SmartSolar, started from the app menu, on the Lock Screen and in the Dynamic Island.

## VE-Display Pro

CarPlay (voice readouts, Siri, widgets, Live Activities) and the Apple Watch app each include their own one-time free trial, so both can be tried independently. VE-Display Pro is a single one-time purchase, no subscription, that unlocks unlimited use of both.

## Privacy

VE-Display decodes BLE advertisement packets locally on the iPhone.

- No personal data collection.
- No telemetry.
- No cloud synchronization.
- No external API calls.
- Advertisement keys remain local to the app preferences.

## Known Limitations

- iOS heavily throttles Instant Readout advertisement delivery once the iPhone screen is off, for every device except the SmartShunt under its optional background GATT connection (see Background Updates above).
- Orion XS output current is estimated, not decoded from a confirmed dedicated field.
- Lynx Smart BMS support is new and not yet verified against real hardware in every configuration.
- Only the devices listed above have been verified with real logs so far.
- Additional Victron devices may work if they use already-supported Instant Readout record types, but they should be validated with real BLE logs before being listed as supported.

## Credits

VE-Display is based on the Victron BLE Instant Readout manufacturer data format, on Victron's published SmartShunt BLE GATT service documentation, and on practical validation against real Victron Energy devices.

Thanks to the open-source Victron BLE ecosystem and community research around Victron Instant Readout decoding.

## License

This project is licensed under the MIT License. See [LICENSE](LICENSE).
