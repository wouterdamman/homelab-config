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
2. Per-device or per-group allow rules, each limited to the destination ports the device needs (ports come from a week of observed flows plus vendor documentation):

   | Rule | Devices | Ports |
   |------|---------|-------|
   | `IoT Cloud - Sonos` | Sonos Center, Links, Rechts, Keuken, Werkkamer | tcp 80, 443 |
   | `IoT Cloud - TV` | TV Woonkamer | tcp 80, 443, 5228 |
   | `IoT Cloud - TV QUIC` | TV Woonkamer | udp 443 |
   | `IoT Cloud - Nest` | Nest Gang, Overloop, Zolder | tcp 443, 9543, 11095 |
   | `IoT Cloud - Panasonic` | Panasonic Airco Zolder | tcp 443, 1443 |
   | `IoT Cloud - Viessmann` | Viessmann CV-ketel | tcp 80, 443, 8883 |
   | `IoT Cloud - Brel` | Brel Hub Zonwering | tcp 8443, 8883 |
   | `P1 → WAN` | HomeWizard P1-meter | tcp 443 |
   | `SolarEdge → WAN (Ping)` and `(Cloud)` | SolarEdge Omvormer | icmp; tcp/udp 443 |
   | `Eufy → WAN (Ping)` and `(Cloud)` | Eufy X10 | icmp; tcp 443, 8883 |
   | `HP OfficeJet → WAN (XMPP Instant Ink)` | printer | tcp 5222, 5223 (only the Instant Ink service) |

   Nest 443/9543 come from community documentation, not from observed traffic. The Eufy random high UDP ports (33xxx, probably P2P/STUN for remote view) and SolarEdge tcp 80 stay blocked. Instant Ink talks to `xmpp008.hpeprint.com` over XMPP; port 80/443 for the printer (HP web services, firmware) is blocked on purpose. If Instant Ink stops reporting, try adding 443 first. If a cloud feature stops working, check blocked flows for that device and add the port to its rule.
3. `IoT Cloud → WAN` (all ports, 15 MACs) is the old broad rule. It is disabled and kept as rollback until the per-device rules have proven themselves; re-enable it to restore full cloud access. It will be deleted after that.
4. `IoT → WAN (tijdelijk per device)` allow, disabled by default. Source is a MAC list, controlled from Home Assistant. It is enabled while the wall tablet (Samsung Galaxy Tab A11, `.50`) is in the list.
5. `IoT → WAN (update-venster, alles)` allow tcp 80/443, disabled by default. Whole zone, turned off automatically after 2 hours.
6. `IoT × WAN (default deny)` block, logging on. It must stay the last IoT to External policy.

**Rule order:** a new rule in a zone pair gets the highest index and ends up below the default deny. Recreate the deny rule (POST a copy, DELETE the old one) to put it last again; a PUT with a new `index` does not reorder.

The SolarEdge Omvormer is `84:d6:c5:3d:27:80` (wired, `.228`).

No internet: Shelly, Slide, Tailwind, Siemens appliances (HA uses the local `homeconnect_ws` integration), HomeWizard watermeter (HA reads it locally; the HomeWizard app is being phased out), SLZB-06, printer (except Instant Ink above). DNS, DoT and DoH to the internet stay blocked (all DNS goes through AdGuard).

Giving a device internet for a firmware update: switch in Home Assistant (per device) or the update window.

### Wall tablet

Samsung Galaxy Tab A11 (`.50`) is a Home Assistant wall tablet. It has no internet by default; the per-device switch in Home Assistant turns it on temporarily (for app and Android updates). It always reaches Home Assistant through the dedicated rule `Wandtablet → HomeAssistant (HTTPS)` (tcp 443 to the app-gateway `10.0.10.241`). Install the Companion/kiosk app and updates before closing the internet.

## Checking blocked traffic

UniFi: Insights, Flows, filter action Blocked, source zone IoT, destination External. A device without internet that shows many blocks is normal; only add it to the allowlist when something stops working.

Expected blocks seen on 2026-12-12 (no action needed, Home Assistant talks to these devices locally):

| Device | Blocked traffic | Why it is fine |
|--------|-----------------|----------------|
| Siemens washer, dryer, coffee machine | AWS, tcp 443 | Home Connect cloud; HA uses `homeconnect_ws` |
| Slide ×2 | AWS, tcp 8883 (MQTT) | cloud retry; local API used |
| Tailwind garage door | AWS tcp 8883/443, one Tencent Cloud address tcp 8080 | cloud retry/telemetry; local integration used |
| HomeWizard watermeter | `*.homewizard.com` tcp 443 | cloud retry; HA reads it locally |
| Eufy X10 | `ping2.ui.com` tcp 443 (rule `IoT × DoH`) | UniFi ping, not Eufy traffic; noise |
| Tablet | Google ranges | Android connectivity checks while internet is off |

HP OfficeJet also tries `*.hpeprint.com` and `h10141.www1.hp.com` on 80/443: blocked on purpose, only Instant Ink reporting over XMPP is kept. A device whose firmware only needs the cloud occasionally (updates) goes in the allowlist or gets the Home Assistant switch.

## Notes

- The DHCP NTP option is off on this network (the gateway does not answer NTP).
- Shelly settings: cloud off, Matter off, BLE off (except chosen proxies), default NTP server kept, IP via DHCP reservation (no static on the device).
- Client to IoT traffic is blocked by default. A Mac on `Gadget Galaxy` is the way to reach IoT devices directly.
