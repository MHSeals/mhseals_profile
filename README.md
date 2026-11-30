# mhseals_profile

### Overview

MHSeals' profiles for [astro_dock](https://github.com/1unarzDev/astro_dock): every fact about our fleet, boats,
network and hosts lives here, so astro_dock stays team-agnostic.

| Directory | Holds |
| --- | --- |
| `roboboat/` | The fleet: `profile.yaml`, `topology.yaml`, `secrets.keys`, `hosts.yaml` (repositories by role) and the shared device YAMLs |
| `blastoise/` | Our boat: network, devices and roles, radios, lidar, hull and thruster wiring |
| `squirtle/` | Second vessel, a stub until its values are known |
| `sim/` | This machine only: ROS domain 101 and its own state file, so a sim run never touches the boat's values |
| `control_station/` | The role of every operator laptop (RTK base, gateway, time) |

### Usage

```bash
astro profile sync https://github.com/MHSeals/mhseals_profile.git COMMIT   # once per machine
astro whoami                 # this machine's host, vessel and station
astro env LIDAR_IP           # one value of the vessel's network env
astro secrets check          # the missing secret names (never values)
astro device hosts apply     # check the synced commit out on every host
```

A field edit is one commit here. Push it, run `astro profile sync URL COMMIT` on the operator laptop, then
`astro device hosts apply`. When a resolved value changes on purpose, regenerate `tests/data/resolved-baseline.json`
with `tests/resolved.py` in the same commit.

Credentials are never in a repository. Put the keys named in `roboboat/secrets.keys` in `~/.config/astro/secrets.env`
(mode 600).

### Blastoise network

The operator laptop is the gateway and reaches the boat over a bridged Ubiquiti link, so everything is on one flat LAN,
`192.168.0.0/24`.

| Address | Device |
| --- | --- |
| .1 | DD-WRT router: DHCP, DNS, Wi-Fi |
| .2 | Gateway laptop (tranquility) |
| .21 / .22 | Bullet AC (station) / Rocket 5AC Lite (boat) |
| .100–.149 | DHCP pool |
| .152 / .153 | blastoise-odroid (boat computer) / blastoise-jetson (camera host) |
| .201 | VLP16 lidar |

### Development

```bash
python3 -m pytest -q tests
```
