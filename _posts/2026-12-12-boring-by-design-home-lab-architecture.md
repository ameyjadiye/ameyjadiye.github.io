---
layout: post
title: "Boring by Design: A Home Lab Architecture I'd Comfortably Run in Production"
tags: homelab selfhosting networking raspberry pi linux devops docker vpn
mermaid: true
social_image: https://amey.jadiye.in/images/my_lab.jpg
---

<div style="text-align:center;">
<img align="center" src="/images/my_lab.jpg"/>
</div>
<br/>

It began, as these things do, with a box of hardware I couldn't throw away.

Two Raspberry Pi 5s, one of which I call **redboy** and the other **blackboy** — a naming convention I defend fiercely and would lose any argument about in a professional setting _(their names come from their casing color, btw)_. A Raspberry Pi 1B from a much earlier chapter of my life. A Zero 2 W I bought for a project that never shipped. A Pentium 4 that has survived three jobs and two flat moves. Four routers, one of which is a TP-Link ER605 sitting under a desk doing nothing more dramatic than blinking. And a main PC that I use for work, from which I SSH into everything else, because that's where the comfort is.

Everything was connected. Nothing was *designed*. There's a difference, and it took me a embarrassingly long time to learn it.

Here is the cast of characters as it stands today.

| Device | My nickname | Official role | Why it earns its power plug |
|---|---|---|---|
| RPi 5, 8 GB + dual 2.5G HAT + SSD | **blackboy** | **The Brain** — Docker host, DNS, NAS, media, Git, backups | Fastest storage, fastest NIC, most RAM. Anything stateful lives here. |
| RPi 5, 4 GB | **red boy** | **The Lab** — k3s sandbox, CI runner, local AI experiments, print server, secondary DNS | Fast enough to be useful, disposable enough to break. |
| RPi 1B, 1 GB | **pib** | **The Canary** — secondary DNS, uptime watchdog, GPIO sensor node | Draws roughly the power of an LED and is the last thing standing. |
| RPi Zero 2 W | **zerow** | **The Nerve End** — Bluetooth proxy, physical backup button, relays | The only part of the lab that can touch the physical world. |
| Pentium 4, 1 GB | **p4** | **The Dust Catcher** — PXE boot server, print server, then retired | Honest truth: it's the weakest link, and it knows it. |
| Main router (ONT combo) | **edge** | Fiber termination, routing, main WiFi, DHCP | The ISP's box. Fighting it is a losing battle, so I don't. |
| ER605 | **vpnbox** | **The Vault Door** — VPN concentrator, policy router for work traffic | A separate routing plane for traffic I actually care about. |
| Main PC (dual NIC) | **mainpc** | Control room, the only machine on two network planes | Where I work, so it has to be boring and reliable. |
| D-Link DIR-605L | **dlink** | Dumb AP for the workshop and legacy 2.4 GHz junk | Fast Ethernet ports and ancient WiFi make it perfect for IoT. |

## The three nights that forced the redesign

I didn't redesign my network because I read about VLANs. I redesigned it because of incidents.

The first was the DNS night. Blackboy went down mid-weekend for an upgrade I thought would take ninety seconds. It took forty minutes because I couldn't resolve the hostname of the box I was trying to reach, and my phone's "internet" appeared broken to the family. Nothing was wrong with the internet. My house just couldn't remember what its own devices were called. That night I learned the first hard lesson of home labbing: **a single device should never be the only thing standing between you and a basic service.**

The second was slower and more insidious. My main PC has two network ports, and for months one of them was plugged into the main router and the other into the ER605, both on the same subnet, both quietly advertising themselves as the gateway. Nothing "broke" in any dramatic sense — and that was the problem. Some traffic left one way, some the other. Downloads behaved strangely. A VPN connection would work and then inexplicably won't. I spent an evening convinced my ISP was throttling me. It wasn't my ISP. It was me, wiring two default gateways into one machine and trusting Windows to arbitrate.

The third was the arithmetic. I finally sat down and calculated what the Pentium 4 costs me to keep alive out of habit. A machine that idles around a hundred watts runs 8,760 hours a year, which is close to nine hundred units of electricity annually — spent on a box that does less than the Zero 2 W sitting beside it. The Pi 1B costs me almost nothing to keep plugged in, so it earns a job. The Pentium 4 was burning money out of sentiment, and sentiment doesn't pay an electricity bill.

Those three nights gave me five rules, and I've kept them stuck to the inside of the cupboard where blackboy lives.

**One gateway.** Only the main router hands out addresses. Every other box in the house is a server, never a router. This is the rule that killed the second incident.

**One name for everything.** Hostnames match my labels exactly, DNS resolves them, and I have not typed a raw IP address into anything in months.

**State lives on blackboy.** Backups, media, Git, configuration. Everything else is stateless and can be rebuilt in an afternoon, which means I can be reckless with it.

**Every device must have a job that gets measurably worse if the device disappears.** If I can't articulate that job out loud, the machine doesn't belong in the lab.

**Nothing is exposed to the internet.** WireGuard or Tailscale, always. No port forwarding, no exceptions, no "just this once."

## The shape of it now

```mermaid
flowchart TB
  INET(["Internet - Fiber"]):::net --> ONT["ISP ONT"]:::net
  ONT --> GW["MAIN ROUTER 'edge'<br/>routing + DHCP + main WiFi<br/>192.168.1.1"]:::edge

  subgraph TRUST["Trusted LAN - 192.168.1.0/24"]
    direction TB
    GW --- PC["mainpc<br/>NIC1 = default gateway"]:::work
    GW --- BB["blackboy<br/>RPi5 8GB - NVMe + dual 2.5G<br/>DNS, Docker, NAS, Git, media"]:::srv
    GW --- RB["red boy<br/>RPi5 4GB<br/>k3s lab, CI, local AI, print"]:::lab
    GW --- PIB["pib<br/>RPi 1B<br/>DNS secondary, watchdog, sensors"]:::tiny
    GW --- DL["dlink DIR-605L<br/>dumb AP - 2.4GHz legacy"]:::edge
    DL -.WiFi.-> IOT["IoT / old printer / junk"]:::junk
    GW -.WiFi.-> TV["Smart TV<br/>Jellyfin client + dashboard kiosk"]:::client
    GW -.WiFi.-> PH["Phones / laptops"]:::client
  end

  subgraph VPNPLANE["VPN plane - 192.168.60.0/24"]
    direction TB
    GW --> ER["vpnbox ER605<br/>VPN concentrator, policy router"]:::sec
    ER --> PC2["mainpc NIC2<br/>no default gateway here"]:::work
    ER <-.->|"WireGuard / IPsec"| OFFICE["Office / remote site"]:::sec
  end

  BB ==>|"2.5GbE direct attach"| PC2
  BB -.->|"rsync / Borg nightly"| RB
  RB -.->|"offsite push, rclone"| CLOUD["Object storage"]:::cloud
  PIB -.->|"alert if blackboy unreachable"| PH

  classDef net fill:#1f2937,color:#fff,stroke:#111
  classDef edge fill:#0f3d3e,color:#fff,stroke:#0a2a2b
  classDef srv fill:#111827,color:#7dd3fc,stroke:#7dd3fc
  classDef lab fill:#3b1d5f,color:#e9d5ff,stroke:#c084fc
  classDef tiny fill:#422006,color:#fde68a,stroke:#f59e0b
  classDef work fill:#1e3a8a,color:#fff,stroke:#60a5fa
  classDef sec fill:#7f1d1d,color:#fff,stroke:#fca5a5
  classDef client fill:#064e3b,color:#fff,stroke:#34d399
  classDef junk fill:#374151,color:#d1d5db,stroke:#9ca3af
  classDef cloud fill:#0c4a6e,color:#fff,stroke:#38bdf8
```

Look closely at the two thick lines in the middle of that diagram. The 2.5 GbE cable running from blackboy straight to my main PC is the best upgrade I made, and it cost nothing. I'll explain why in a moment, because most people get this part wrong.

## Blackboy: the only machine that really matters

Blackboy is the one box with fast storage, a fast network card, and enough memory to matter, so that's where anything I'd be genuinely upset to lose lives. Everything else in the lab is a stateless client of it, which is a philosophical position as much as an architectural one.

On it runs a set of Docker stacks, one `docker-compose.yml` per stack, all of it committed to the private Git repository that also lives on it. AdGuard Home handles network-wide ad blocking and, more importantly, becomes the authoritative DNS for the house, so `blackboy.home` and `redboy.home` simply resolve and I stop caring about addresses. Samba and NFS on the NVMe make it a NAS that the TV, the PC and both Pi 5s can mount without complaint. Jellyfin feeds the living room TV, though I've learned to use direct play and let the television do the decoding rather than expecting a Pi to be a transcoding farm — it isn't, and pretending otherwise is how you end up with a hot case and a stuttering film.

Home Assistant, Mosquitto and Node-RED sit alongside them, with Gitea for Git and Vaultwarden for passwords. And then there are the two quiet services that do more work than their share: a chrony NTP server, so every Pi in the house keeps time from one place, and a log collector, so when something misbehaves at three in the morning the evidence is already sitting on disk next to my bed rather than buried on a device I'd have to go and find.

Now, the two 2.5 GbE ports on that HAT. The tempting move is to bond them and dream of five gigabits. Don't. The Pi 5's PCIe expansion path is a single lane, so two 2.5 GbE controllers sharing it are capped by that lane, not by the NICs — you've built a more expensive one-gigabit-and-a-half link with extra heat. Instead I treat them as two completely separate jobs. Port one goes to the main router and does ordinary LAN service traffic. Port two goes straight into the second NIC of my main PC on a private point-to-point link, and that cable exists for exactly one purpose: moving bulk data.

```bash
# blackboy: 10.255.255.1/30    mainpc: 10.255.255.2/30
# no gateway, no DNS, no DHCP. Just a pipe.
rsync -aHAX --info=progress2 /srv/nas/photos/ mainpc@10.255.255.2:/backup/photos/
```

My nightly photo library sync went from nine minutes to under three, and — this is the part I actually value — it stopped competing with everything else in the house for bandwidth. Nobody notices the television buffering anymore, because backups no longer share the road with Netflix.

## Red boy: the disposable genius

Red boy has one governing rule, and it's the reason he exists: **anything I would be willing to reimage is allowed to run here.** That includes experiments that are guaranteed to break him, which is precisely his value.

He runs a single-node k3s cluster, which is my Kubernetes teaching environment and also my rehearsal space for the day I decide the lab deserves orchestration. He runs the CI runner that builds containers for Gitea, which is why builds never make blackboy feel sluggish. He is my local AI toy box, where Whisper transcribes voice for Home Assistant automations and a one-to-three-billion-parameter model runs badly enough to be humbling but well enough to be interesting. He is the print server for an old USB printer with no network stack, and the scanner server for one that has never met a computer.

But the two roles that justify him architecturally are these: he runs a *second* copy of the DNS stack, so when blackboy reboots for an upgrade the house doesn't lose its memory. And he is the machine that pushes blackboy's snapshots off-site. Backups that originate and terminate on the same box are a comfort ritual, not a backup. Red boy is what makes the third copy leave the building.

He's also, quietly, the emulation station on the TV, because I'm not a machine either.

## Pib: the canary, and why the oldest hardware earns the most responsibility

The Pi 1B is 2012 silicon and I've made peace with that. Its value isn't compute. Its value is that it draws about the power of a status LED and it will be the last thing in the house still awake.

It runs a secondary DNS resolver and sinkhole, which is cheap insurance against the incident that started all of this. It holds a 1-Wire temperature and humidity sensor that feeds Home Assistant. And it does the one job nothing else can do: it watches blackboy and screams if blackboy stops answering.

That last point deserves the emphasis it deserves, because it's the mistake I see most often in home labs. **A monitoring agent must not share a failure domain with the thing it monitors.** An uptime dashboard running on the machine being monitored tells you nothing exactly when you need it to tell you something. An eight-year-old Pi on a one-and-a-half-watt budget has no opinion about compute and infinite patience for being the alarm clock.

If pib dies of old age tomorrow I lose a sensor and a comfort blanket. That is exactly the correct amount of dependency for a machine that old.

## Zerow: the part that touches reality

The Zero 2 W is small, wireless and has GPIO, so it became the lab's nervous system. Its highest-value job, by an enormous margin, is being a Bluetooth proxy for Home Assistant: a cheap board that makes BLE thermometers and door sensors actually behave across a house with concrete walls. Everything else it does is smaller but satisfying — a physical button on the GPIO header that triggers a Borg snapshot on blackboy, because a tactile button works when the network is on fire and a dashboard doesn't; a relay for the garage door and the balcony watering pump; a little display for a calendar that I stare at more than is reasonable.

## P4: the honest conversation

I kept the Pentium 4 for two years without a job, which I now recognise as hoarding with a PSU.

When I finally did the maths — close to nine hundred kilowatt-hours a year of idle draw — I stopped pretending it was a server and gave it three deliberately temporary jobs instead. It is the PXE boot server for the lab, running dnsmasq and TFTP, which means that when I need to resurrect a Pi or wipe and reimage an old laptop, I don't need to hunt for a USB stick and a disk image; I just point the thing at p4 and let it boot. It is the serial console escape hatch, with a couple of USB-serial cables running out to the Pis, which is how I'll debug the day a network config goes wrong in a way that removes network access. And it is the burner box, where I test destructive things — bad firmware flashes, disk-wiping scripts — before I try them on hardware I care about.

Then it gets retired, and I've given that a date rather than a feeling. Sentiment is not a backup strategy and it certainly isn't a job description.

## The edge, the vault door, and the two control planes

The main router is the ISP's ONT-combo, and my rule for it is deliberate boredom: it is the only DHCP server in the house, every server device has a static reservation behind it, and its guest SSID with client isolation is my IoT cage. Nothing clever is built on top of firmware I don't control. If the ISP ever lets me put it in bridge mode, that becomes the day the ER605 stops being a side quest and becomes the actual router — but that's a future chapter, not a weekend afternoon.

The ER605 is the interesting one, because for most of its life in my house it was a liability. Wired into the main router's LAN, with my main PC also plugged into it, it was quietly creating the split-homed mess I described earlier. Its job now is narrower and better: it terminates the VPNs, the site-to-site tunnel to the office and the WireGuard tunnel for my laptop when I'm away, and it is the *only* path for traffic destined for networks that genuinely need it. Everything else in the house doesn't know it exists, which is how a policy router should behave.

My main PC is the control room, and the second NIC is a feature now rather than an accident. It keeps one default route, via the main router. The direct 2.5 GbE link to blackboy has no gateway at all, just a static route for a /30. And the ER605 gets routes only for the specific ranges that live behind it. Here's roughly what that looks like on Windows, and here's the reasoning I'd apply to any dual-homed box you're tempted to wire up:

```powershell
# NIC 1 keeps the single low-metric default route. Leave it automatic.

# NIC 2: direct link to blackboy. No gateway, static route only.
New-NetRoute -DestinationPrefix "10.255.255.0/30" -InterfaceIndex $idx2 -PolicyStore ActiveStore

# Work traffic via the ER605 - only the ranges that actually live there.
route -p add 10.20.0.0 mask 255.255.0.0 192.168.60.1
route -p add 172.16.0.0 mask 255.255.0.0 192.168.60.1
```

```mermaid
flowchart TD
  START(["mainpc has 2+ network legs"]) --> Q1{"Do both legs sit on<br/>the SAME subnet?"}
  Q1 -->|"Yes"| BAD["Bad - loop / asymmetric<br/>routing risk. This was me."]:::bad
  BAD --> FIX1["Put each leg on its own subnet.<br/>Never two defaulted NICs in one range."]:::fix
  Q1 -->|"No"| Q2{"Should ALL traffic<br/>use both legs?"}
  Q2 -->|"Yes"| BOND["Bond or ECMP.<br/>Needs switch support - defer it."]:::maybe
  Q2 -->|"No"| Q3{"What is the second leg FOR?"}
  Q3 -->|"Bulk backup only"| P2P["Private point-to-point /30.<br/>No gateway, no DNS."]:::good
  Q3 -->|"Work / VPN traffic"| POLICY["Route only specific<br/>destinations via that leg."]:::good
  Q3 -->|"Isolation / testing"| VLAN["Separate VLAN + firewall rules."]:::good
  FIX1 --> DONE(["Ship it, then write it down"]):::done
  P2P --> DONE
  POLICY --> DONE
  VLAN --> DONE

  classDef bad fill:#7f1d1d,color:#fff
  classDef fix fill:#78350f,color:#fff
  classDef good fill:#14532d,color:#fff
  classDef maybe fill:#374151,color:#fff
  classDef done fill:#0c4a6e,color:#fff
```

The D-Link, meanwhile, is in the drawer's best possible role. Its ports are Fast Ethernet, its WiFi is 2.4 GHz only, and its cryptography belongs in a museum — which makes it ideal as a wired drop for the workshop and a legacy AP for the junk that chokes on modern WiFi. It sits on its own subnet behind client isolation and it can never touch blackboy. I wouldn't buy another one; I'm using what I have.

## The plan on paper, because paper doesn't drift

| Address | Subnet | Owner | Notes |
|---|---|---|---|
| `192.168.1.1` | Trusted LAN | edge | Gateway, DNS forwarder |
| `192.168.1.10` | Trusted LAN | blackboy | Static reservation |
| `192.168.1.11` | Trusted LAN | redboy | Static reservation |
| `192.168.1.12` | Trusted LAN | pib | Static reservation |
| `192.168.1.13` | Trusted LAN | zerow | Static reservation |
| `192.168.1.14` | Trusted LAN | dlink | AP mode, DHCP **off** |
| `192.168.1.20` | Trusted LAN | mainpc | Static reservation |
| `192.168.60.0/24` | VPN plane | vpnbox | Only work/VPN traffic routes here |
| `10.255.255.0/30` | Backplane | blackboy ↔ mainpc | Point-to-point, no gateway |
| `192.168.88.0/24` | IoT | guest SSID | Client isolation, outbound only |

## Living with it

Backups follow the boring, unglamorous 3-2-1 shape: live data on blackboy's NVMe, nightly Borg snapshots pushed from blackboy to red boy, and an encrypted weekly push from red boy to off-site object storage. And then the part everyone skips — I restore something from backup once a month, deliberately, on purpose. An untested backup isn't a backup, it's a superstition.

Monitoring is split on principle. Uptime Kuma runs on blackboy for service health; pib holds the independent watchdog so that "blackboy is down" still produces a noise somewhere I'll hear it. Logs ship centrally to blackboy, so I'm never SSHing around hunting for clues across four machines.

Updates go blackboy first, because it's the dependency, and red boy is the canary for OS and kernel upgrades before blackboy ever sees one. That ordering — lab before brain — is the entire reason I own two Pi 5s instead of one.

And when things break, the blast radius is now something I can predict rather than discover:

| Dies | What hurts | What survives |
|---|---|---|
| pib | A sensor, and my peace of mind | Everything |
| zerow | BLE sensors go blind | Everything |
| p4 | Netboot and printing | Everything |
| red boy | CI builds, the lab, the off-site push | Core services — pib is secondary DNS |
| **blackboy** | NAS, media, Home Assistant, Git | The internet keeps working. That's the win. |
| edge | Everything | Nothing. Call the ISP. |

What I've consciously decided *not* to buy is just as important. Not another router — I have three and need none. Not 10 gigabit everything, which would mean a switch, NICs, cables and heat problems to move files between two boxes that already saturate a gigabit. Not a four-bay NAS until backups are automated and restore-tested, because a NAS before backups is just a louder way to lose data. And not a rack-mounted KVM, which is delightful and solves in a console cable what I'd otherwise solve in a shopping cart.


## What I didn't expect

I thought the interesting part of this would be a purchase. It wasn't. It was realising that my Raspberry Pis aren't a server — they're a team, and each one exists to make the others better. Blackboy holds the state. Red boy breaks things safely so blackboy doesn't have to. Pib tells me when the house goes quiet. Zerow touches the physical world. The Pentium 4 boots the things that won't boot, and is on a schedule to leave.

Nine boxes. One of them is still, functionally, a paperweight with a power supply attached — and that's genuinely fine, as long as I'm honest about which one it is and I've given it a date to go.

If you take one line from all of this, take this one: **every device in your lab must have a job that measurably gets worse when that device disappears.** If you can't answer that question out loud, it isn't part of your home lab. It's clutter with an LED.
