# Cisco Packet Tracer Basics

This repo is my log of learning computer networking with **Cisco Packet Tracer**, one lesson at a time.

Each lesson has its own topology files (`.pkt`), notes, and device configs. The goal is to go from basic concepts (cables, IP addressing, switches) to more involved setups (routing, VLANs, services) and keep a record of what I learned along the way.

---

## How this repo is organized

The repo uses **branches** to keep lessons apart:

| Branch     | What it holds                                    |
|------------|--------------------------------------------------|
| `main`     | This README: the overview and index of lessons   |
| `lesson-1` | Everything for Lesson 1 (in a `lesson-1/` folder) |
| `lesson-2` | Everything for Lesson 2 (in a `lesson-2/` folder) |
| ...        | One branch per lesson                            |

### Why lesson folders are hidden on `main`

On `main`, the `.gitignore` contains:

```
/lesson-*/
```

That keeps every `lesson-N/` folder out of `main`, so `main` stays a clean landing page. Each lesson's files are committed only on that lesson's branch.

### Layout of a lesson branch

```
lesson-N/
├── README.md        # What the lesson covers, steps, and what I learned
├── topology.pkt     # Packet Tracer file
├── configs/         # Device configs (show running-config output, etc.)
└── screenshots/     # Optional images of the topology or results
```

---

## Viewing a lesson

1. Switch to the lesson's branch, on GitHub (branch dropdown) or locally:
   ```bash
   git checkout lesson-1
   ```
2. Open the `lesson-1/` folder.
3. Read its `README.md` and open the `.pkt` file in Cisco Packet Tracer.

---

## Adding a new lesson

```bash
git checkout main
git checkout -b lesson-N        # create the lesson's branch from main
mkdir lesson-N                  # add the .pkt file, notes and configs here
git add -f lesson-N             # -f because main's .gitignore excludes lesson-* folders
git commit -m "Lesson N: <topic>"
git push -u origin lesson-N
```

Then switch back to `main` and add the lesson to the index below.

---

## Lesson index

| #  | Branch     | Topic | Status      |
|----|------------|-------|-------------|
| 1  | [`lesson-1`](https://github.com/anonymousdua/Cisco-Packet-Tracer-Basics/tree/lesson-1) | Connecting two PCs directly with a cross-over cable | Done |
| 2  | [`lesson-2`](https://github.com/anonymousdua/Cisco-Packet-Tracer-Basics/tree/lesson-2) | Basic hub network with six PCs in a star layout | In progress |

---

## Requirements

- [Cisco Packet Tracer](https://www.netacad.com/cisco-packet-tracer), free with a Cisco Networking Academy account
- Git, to switch between lesson branches

---

## About

This is a personal learning project. The notes and configs show my understanding at the time of each lesson, so early lessons may contain mistakes that later lessons correct.
