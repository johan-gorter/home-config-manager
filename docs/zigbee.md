# Zigbee

## Choosing a coordinator

| | Network coordinator (Ethernet/PoE) | USB stick |
|---|---|---|
| Placement | Anywhere central in the house, away from the server | On a USB extension cable |
| Device name | `tcp://<ip>:6638` — stable with a DHCP reservation | Needs a udev rule (below) |
| Failure mode | Can hang; first aid is a power cycle | Device name can change after a reboot |

A network coordinator (for example an SMLIGHT SLZB model) is the more flexible
choice: the server can sit wherever it is convenient, and some models carry a
second radio for Thread. Some have a USB-C port that is **only for power and a
service console**, not for Zigbee — check before planning on it.

Set `serial.adapter` to match the chipset: `ember` for Silicon Labs EFR32,
`zstack` for TI CC26xx. See
[`examples/zigbee2mqtt-configuration.yaml`](../examples/zigbee2mqtt-configuration.yaml).

### USB: stable name and an extension cable

`/dev/ttyUSB0` depends on enumeration order. If it moves, Zigbee2MQTT does not
start and **no light works**. Give the stick a fixed name with a udev rule
([`examples/99-zigbee.rules`](../examples/99-zigbee.rules)) and use `/dev/zigbee`
everywhere. Match on serial number; cheap CH340-based sticks often lack a unique
one, then match on the USB port path.

Put the stick on a **USB extension cable**, away from the computer. USB 3 ports
and SSDs radiate across the 2.4 GHz band; a stick plugged straight into a laptop
loses most of its range, and a better antenna does not make up for it.

## Channel

Zigbee and 2.4 GHz WiFi share the band. **Choose the channel before anything
joins** — changing it later means re-pairing every device.

1. Look at which 2.4 GHz WiFi channels are in use, yours and the neighbours'
   (a WiFi analyser app on a phone).
2. **Pin your own access points to fixed 2.4 GHz channels** (1, 6 or 11).
   Mesh systems choose automatically by default; an access point that drifts
   next to your Zigbee channel shows up as random, unexplained Zigbee dropouts
   across the whole house.
3. Pick the Zigbee channel furthest from all of them. 15, 20 and 25 avoid WiFi
   channels 1, 6 and 11; 25 is right above channel 11, so keep WiFi off 11 if
   you choose 25.

Keep as many WiFi devices as possible on 5 GHz.

## Building the network

- **Routers first, battery devices afterwards.** Only mains-powered devices
  (fixed lamps, plugs, switch modules) route; battery sensors and buttons do not.
  A device picks its parent when it joins, so a sensor that joins before the
  routers are in place ends up on the coordinator from a bad spot, and stays
  there.
- **Pair devices at their final location**, not next to the server.
- **A few reliable routers beat many cheap ones.** Some cheap plugs route badly
  and drop their children.
- **Prefer Zigbee for multiprotocol devices** (Zigbee + Bluetooth + Matter):
  only Zigbee allows the direct button-to-lamp bind of
  [light-with-fallback.md](light-with-fallback.md).
- **Name devices before using them** in automations. A scheme that works well:
  lowercase, device type plus a number (`lamp-3`, `button-2`, `sensor-motion-1`),
  with the room as the HA **area** rather than part of the name. Devices move
  between rooms; names that contain the room then lie.

## Back up `coordinator_backup.json` immediately

Zigbee2MQTT writes `coordinator_backup.json` with the network key and device
table. Lose it after a coordinator failure and you re-pair every device in the
house and redo every bind. It is the most valuable file of the whole setup. See
[backup.md](backup.md).

## When the coordinator hangs

Network coordinators can hang: no ping, no web UI, Zigbee2MQTT restarting in a
loop. HA itself keeps running and Zigbee2MQTT resumes by itself once the
coordinator is back. **First aid: unplug its power for 10 seconds.** If it
recurs, update its firmware, then suspect the power supply (use a good 5 V ≥ 2 A
adapter or PoE) and the network cable/port.

Make sure you hear about it: a monitoring automation on
`binary_sensor.zigbee2mqtt_bridge_connection_state` that notifies your phone
after 5 minutes offline
([`examples/homeassistant/monitoring-automations.yaml`](../examples/homeassistant/monitoring-automations.yaml)).
It cannot report HA itself being down — that needs an outside check.

Lights on direct binds keep working during such an outage, **provided the
buttons' parent is not the coordinator** — see
[light-with-fallback.md](light-with-fallback.md#verifying-it-actually-works).

## When a single bulb is slow or stays on

Symptom: a bulb reacts seconds late, or keeps burning after a fade to off
while HA, Zigbee2MQTT and the bulb itself all report "off".

1. **Is it the network or the bulb?** Toggle it and compare timestamps: the HA
   logbook (command) against the Zigbee2MQTT log (the bulb's report). If the
   report arrives within a second but the light changes seconds later, the
   network is fine and the bulb itself has hung.
2. **Compare with an identical bulb.** In Zigbee2MQTT, read the same attributes
   on both (`/set` with `{"read": {"cluster": "genLevelCtrl", "attributes":
   [...]}}`, also `genOnOff` and `genBasic`). Equal settings rule out a
   configuration difference.
3. **First aid: cut the bulb's power once for 10 seconds** (wall switch or
   breaker). Not several times in a row: many bulbs factory-reset after about
   six on/off cycles and then have to be paired again.
4. If it comes back, swap it with an identical bulb elsewhere. If the fault
   follows the bulb, replace it.

Cheap bulbs often report no firmware version and get no updates through
Zigbee2MQTT, so "update the firmware" is usually not an option.

## Moving or replacing a device

- **Remove a device from Zigbee2MQTT only once it is really retired.** A lamp
  that is only moving keeps its pairing: change its area in HA and its Zigbee
  groups, nothing more. After a remove (especially `force: true`, used when the
  device is unreachable) it has to be factory-reset and paired again, and HA
  may bring back its old entity with stale labels — check them.
- **Factory resets with the wall switch differ per brand, and the timing
  matters.** Look up the device's page on zigbee2mqtt.io before trying.
  Some want quick on/off cycles; AwoX/EGLO bulbs want a slow rhythm (off
  ≥ 30 s, then on 1 s / off 6 s three times, on 12 s / off 6 s twice, then on).
  Done too quickly, nothing happens and nothing shows up in the log. Open
  `permit_join` first: the bulb joins by itself right after the reset.
- **Moving a lamp that is in a button's Zigbee group** (the physical fallback):
  take it out of the old group, add the new lamp to that group, and check that
  automations naming the old lamp follow.

## Firmware and web UIs

The web UI of many network coordinators has **no login**: anyone on the LAN can
change radio modes or flash firmware. Keep guests on a separate network if that
matters to you. When a vendor integration exists in HA (e.g. SMLIGHT), firmware
can be updated from HA — but never update a radio blindly when a specific
firmware version was chosen for a reason; write that reason down in the house repo.
