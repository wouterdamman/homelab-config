# IoT network (VLAN 30)

Subnet `10.0.30.0/24`, SSID `Gadget Galaxy` (2.4 GHz, WPA2), firewall zone `IoT`. Configured via the UniFi Network API; changes are made there, this page is the reference.

## IP plan

| Range | Purpose | Assigned |
|-------|---------|----------|
| .1 | Gateway | |
| .10–.19 | Media | Sonos Center .10, Links .11, Rechts .12 (surrounds, connect via Beam), Keuken .13, Werkkamer .14, TV .15 |
| .20–.29 | Energy / climate | HomeWizard P1 .20, Watermeter .21, Viessmann CV .22, Nest Gang/Overloop/Zolder .23–.25, Panasonic Airco Zolder .26 |
| .30–.39 | Appliances | Siemens Wasmachine .30, Droger .31, Koffiemachine .32, Eufy X10 .33 |
| .40–.49 | Shading / doors | Slide Woonkamer .40, Slaapkamer .41, Tailwind Garagedeur .42 |
| .50 | Tablet | Samsung Galaxy Tab A11 |
| .71 | Brel Hub Zonwering | kept on its original IP (Matter commissioning used a fixed address) |
| .72–.99 | DHCP pool | unknown / new devices |
| .100–.149 | Shelly | .100 Garage Lampen, .101 Keuken (Gen4), .102–.115 reserved for Gen3 per room, .116+ future |
| .150–.199 | Reserved | .150 unknown Murata device, .176 SLZB-06 Zigbee coordinator (hard-coded in Z2M config and firewall) |
| .200–.249 | Legacy fixed | Printer .225, SolarEdge .228 |

New devices: create the DHCP reservation and alias in UniFi before installing, then name the device the same everywhere.

## Naming

- UniFi alias and HA device name: `<Type> <Room> [Function]`, Title Case (`Shelly Slaapkamer Lize Plafond`, `Nest Gang`).
- Device hostname / mDNS: `<type>-<room>[-<function>]`, lowercase kebab-case.
- HA entity ids follow the room plan; a replacement device inherits the old entity id.

## Internet access (IoT to WAN)

Default is deny. Rules, in order (all in the UniFi zone-based firewall):

1. `IoT → WAN (NTP)` allow, UDP 123. The UDM does not serve NTP, so devices use their own server.
2. `IoT Cloud → WAN` allow for devices that need their cloud: Sonos, TV, Nest, Panasonic, Viessmann, Brel hub, HomeWizard P1, Eufy, SolarEdge.
3. `IoT → WAN (tijdelijk per device)` allow, disabled by default. Source is a MAC list, controlled from Home Assistant.
4. `IoT → WAN (update-venster, alles)` allow tcp 80/443, disabled by default. Whole zone, turned off automatically after 2 hours.
5. `IoT × WAN (default deny)` block, logging on.

No internet: Shelly, Slide, Tailwind, Siemens appliances (HA uses the local `homeconnect_ws` integration), HomeWizard watermeter, SLZB-06, printer. DNS, DoT and DoH to the internet stay blocked (all DNS goes through AdGuard).

Giving a device internet for a firmware update: switch in Home Assistant (per device) or the update window.

## Checking blocked traffic

UniFi: Insights, Flows, filter action Blocked, source zone IoT, destination External. A device without internet that shows many blocks is normal; only add it to the allowlist when something stops working.

## Notes

- The DHCP NTP option is off on this network (the gateway does not answer NTP).
- Shelly settings: cloud off, Matter off, BLE off (except chosen proxies), default NTP server kept, IP via DHCP reservation (no static on the device).
- Client to IoT traffic is blocked by default. A Mac on `Gadget Galaxy` is the way to reach IoT devices directly.
