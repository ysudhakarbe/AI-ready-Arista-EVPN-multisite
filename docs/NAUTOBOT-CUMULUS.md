# Phase 6: Nautobot and Cumulus Linux

Goal: a second switch vendor in DC1, and a source of truth with a web page and an API, without touching the 12 Arista switches.

**Status, December 30, 2026:** Nautobot and the Salt master are connected and both Cumulus switches answer. The change below was tested on `cumulus2` directly on the switch. The first change through the Salt master is next. Routing and EVPN on the Cumulus switches are not configured yet.

## Who does what

| Part | Job |
|---|---|
| **Nautobot** | Holds the wanted state: devices, ports, bonds, VLANs. It never touches a switch |
| **Salt master** | Reads Nautobot, fills the template, shows the difference, applies it |
| **Salt minion** | Runs on each Cumulus switch and does the work there (Arista uses proxy minions on the master instead) |
| **NVUE** (`nv`) | The Cumulus tool that checks and applies the config on the switch |

```mermaid
flowchart LR
  NB["Nautobot<br/>wanted state"] -->|"read only"| EP["ext_pillar<br/>cumulus* only"]
  PF["pillar/fabric.sls<br/>wanted state"] --> SM["Salt master"]
  EP --> SM
  SM -->|"state interfaces<br/>NVUE, only the server ports"| CU["cumulus1 · cumulus2<br/>Salt minion on the switch"]
  SM -->|"state fabric<br/>NAPALM, full replace"| AR["12 Arista switches<br/>proxy minions"]
```

## Two vendors side by side

| | Arista | Cumulus |
|---|---|---|
| Source of truth | `pillar/fabric.sls` | Nautobot |
| Salt connection | NAPALM proxy minion, eAPI | Minion on the switch |
| State | `fabric` | `interfaces` |
| What it manages | The whole config (replace) | Server ports, bonds and VLANs only |
| Preview | EOS config session diff | NVUE config compared with the filled template |
| If the switch refuses | Nothing is committed | The pending change is detached |

The uplinks, management port and routing of the Cumulus switches are outside the `interfaces` state on purpose.

## The two switches

Cumulus Linux 5.11.4 (Cumulus VX), leaves in DC1, one uplink to each spine and one test PC each. The addressing is planned, not configured:

| Switch | ASN | Lo0 | VTEP | Link to spine1 | Link to spine2 |
|---|---|---|---|---|---|
| cumulus1 | 65006 | 10.0.250.19 | 10.0.255.19 | 10.0.1.17/31 | 10.0.2.17/31 |
| cumulus2 | 65007 | 10.0.250.20 | 10.0.255.20 | 10.0.1.19/31 | 10.0.2.19/31 |

The spine side must come from the pillar like every other leaf, because the `fabric` state replaces the whole spine config.

## Example: from bonds to single trunk ports

A server that does not support bonding is connected to `swp2` and `swp3`, which are in `bond11` and `bond12`.

```mermaid
sequenceDiagram
  actor E as Engineer
  participant N as Nautobot
  participant M as Salt master
  participant C as cumulus1
  E->>N: Take the ports out of the bonds, delete the bonds
  Note over N,C: Nothing has changed on the switch yet
  E->>M: saltutil.sync_all, saltutil.refresh_pillar
  M->>N: What should cumulus1 look like?
  N-->>M: Ports, bonds, VLANs
  E->>M: state.apply interfaces test=true
  M->>C: Compare the filled template with the switch
  C-->>E: Preview, nothing changes
  E->>M: state.apply interfaces
  C-->>E: Changed, or refused and detached
```

```bash
sudo salt cumulus1 saltutil.sync_all                      # 1. bring the custom state module to the switch
sudo salt cumulus1 saltutil.refresh_pillar                # 2. read Nautobot again
sudo salt cumulus1 state.apply interfaces test=true       # 3. preview, read it for what is missing too
sudo salt cumulus1 state.apply interfaces                 # 4. apply, verify, then the next switch
sudo salt cumulus1 cmd.run "nv show bridge port-vlan"     # 5. verify
```

**Way back:** put the bonds back in Nautobot and run the same commands.

## Lessons learned

- **Prove that the old data does not change.** Before the connection went live, the pillar of all 12 Arista switches was compared with and without Nautobot, at the same moment, on a copy of the master settings. Then again after the restart.
- **`cmd_yaml` can fail when Salt runs as a service user.** It starts its command through that user's login shell. With `nologin` it gets a text instead of data, and the pillar of *every* minion fails. A small `ext_pillar` module that starts no shell solves it.
- **Fail closed.** If Nautobot does not answer, the state refuses to run instead of working with empty data.
- **NVUE shortens names.** `bond11-12` or `swp1,3-4` must be expanded before comparing.
- **Ports that join a bond must lose their own bridge settings first,** or NVUE refuses the change.

## Not in this repo yet

The `interfaces` state, its template, the custom `nvue` state module and the `ext_pillar` module run on the master but are not published here yet. `deploy.sh` mirrors `salt/` with `--delete`, so **add them to `salt/` before the next deploy**, otherwise it removes them from the master.

## Next

- [x] Nautobot next to the Salt master, 14 switches loaded (names, roles, sites, ports)
- [x] Two Cumulus leaves cabled in DC1, Salt minions accepted
- [x] Nautobot connected to Salt for the Cumulus switches only
- [ ] First change through the master: `cumulus1`, verify, `cumulus2`, way back
- [ ] Publish the state, the template and the modules
- [ ] Cables, addresses, VRF and BGP in Nautobot
- [ ] Cumulus underlay and EVPN, spine side from the pillar
- [ ] Compare Nautobot with `fabric.sls`, then decide about moving Arista to Nautobot
