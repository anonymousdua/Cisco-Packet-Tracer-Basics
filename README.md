# Basic Hub Network

Six PCs connected to one hub in a star layout, to see how a hub passes traffic between devices.

![Hub network simulation](images/Animation.gif)

## Topology

| Device | IP address |
| ------ | ---------- |
| PC0    | 10.10.10.1 |
| PC1    | 10.10.10.2 |
| PC2    | 10.10.10.3 |
| PC3    | 10.10.10.4 |
| PC4    | 10.10.10.5 |
| PC5    | 10.10.10.6 |

All PCs connect to **Hub0**. Subnet mask: [subnet mask]

## How it works

- A hub repeats every signal it receives out of every other port, so every PC gets a copy.
- For a unicast frame, only the PC it is addressed to accepts it. The others drop it.
- All ports share one collision domain, so if two PCs send at the same time, their signals collide.

## How to run

1. Open `[filename].pkt` in Cisco Packet Tracer.
2. Switch to **Simulation** mode.
3. Send a PDU from one PC to another.
4. Press **Play** and watch the packet travel.

## What I learned

- A hub sends every frame to every PC, not just the one it is meant for.
- Each PC decides whether a frame is for it and drops it if not.
- More PCs on a hub means more chances for collisions.
