# Lesson 1: Connecting Two PCs Directly

Two PCs connected directly to each other in Cisco Packet Tracer, with no switch or router in between.

## Topology

| Device | Model | IP address |
| ------ | ----- | ---------- |
| PC0    | PC-PT | 10.10.10.1 |
| PC1    | PC-PT | 10.10.10.2 |

**Cable:** copper cross-over

![Two PCs connected with a copper cross-over cable](images/01-topology-two-pcs-crossover-cable.png)

## Steps

### 1. Connect the PCs

I added two PC-PT devices and connected them with a copper cross-over cable. This is the traditional cable for linking two devices of the same type, because it crosses the transmit and receive pairs.

### 2. Assign the IP addresses

On each PC, I opened **Desktop > IP Configuration** and entered its IP address.

![IP configuration of PC0](images/02-pc0-ip-configuration.png)

![IP configuration of PC1](images/03-pc1-ip-configuration.png)

### 3. Confirm the IP and physical addresses

On each PC, I opened **Desktop > Command Prompt** and ran:

```
ipconfig /all
```

This shows the PC's IP address and its physical (MAC) address.

![ipconfig /all output on PC0](images/04-pc0-ipconfig-all.png)

![ipconfig /all output on PC1](images/05-pc1-ipconfig-all.png)

### 4. Test the connection

I pinged one PC from the other:

```
ping 10.10.10.2
```

![Ping from PC0 to PC1](images/06-ping-pc0-to-pc1.png)
