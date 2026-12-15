# lab-station

The station agent for the **Remote Robotics Learning Lab**, part of an EPICS in IEEE project with the IEEE Chicago Section.

Every robot in the lab has its own small computer (a Raspberry Pi 5 or a Jetson Orin Nano). This program runs on that computer. It receives a student's code from the backend, runs it safely in a fresh container, streams the output back, stops runaway code, and resets the robot.

The first version is a **mock station** that runs on any laptop, so the whole system can be built and tested before any hardware arrives.

---

## About the project

The **Remote Robotics Learning Lab** lets high school students program real robots from anywhere, using only a school Chromebook and a web browser. The robots live in one lab. Students sign in, pick a robot, write Python in the browser, press Run and watch the robot move on a live camera feed. Between sessions every robot resets itself, so the lab runs **with no one in the room**.

### The three tracks

Students move through three kinds of robots, from beginner to advanced:

| Track | Level | Stations | What's at each station | What students learn |
|---|---|---|---|---|
| **Maze Robot** | Entry | 5 | A Makeblock mBot2 | Motor control, sensors, line following, obstacle avoidance |
| **Robotic Arm** | Intermediate | 2 | Two 6-axis SO-ARM101 arms (one leader, one follower) and a depth camera | Pick-and-place, inverse kinematics, leader/follower imitation learning |
| **Self-Driving Vehicle** | Advanced | 3 | A self-built 1/10 scale RC truck with a Jetson Orin Nano Super, 360° LiDAR, a camera and wireless charging | SLAM navigation and deep-learning visual driving through an obstacle course |

Students choose a track, and the system gives them any free station in it.

### How the repos fit together

| Repo | Role |
|---|---|
| [`lab-web`](https://github.com/ieee-chicago-epics/lab-web) | The website students, teachers and admins use |
| [`lab-server`](https://github.com/ieee-chicago-epics/lab-server) | The backend: sign-in, sessions, code checks, station control, health and alerts |
| [`lab-station`](https://github.com/ieee-chicago-epics/lab-station) | Runs on each robot's computer: runs student code safely, drives the robot and resets it |
| [`lab-sdk`](https://github.com/ieee-chicago-epics/lab-sdk) | The Python library students use to control the robots |

```
 Student browser ──▶ lab-web ──▶ lab-server ──▶ lab-station (one per robot) ──▶ Robot
                                                  runs student code that uses lab-sdk
```

### Design rules

- **No human in the room.** Every station resets its robot and its surroundings, recharges, checks itself and recovers from crashes on its own. A person is only called when automatic recovery fails.
- **A reset isn't done until it's verified.** A station is only offered to the next student after a camera check confirms everything is back at the start.
- **Safety is enforced on the robot side.** Student code can only *ask* the robot to move. A trusted driver on the station enforces speed, position and time limits.
- **Every run starts clean.** Student code runs in a fresh, locked-down container that is deleted afterwards.
- **Every failure has a fallback:** take the station out of service safely and alert someone.

The first milestone builds the full loop on the Robotic Arm, using a mock station until the hardware is ready. The Maze Robot and the Self-Driving Vehicle follow.

---

## Where this fits

```
                          ┌───────────────────── Station computer (Pi 5 / Jetson) ─────────────────────┐
 ┌──────────────┐  /run   │  ┌────────────────┐  starts/kills  ┌──────────────────────┐              │
 │  lab-server  │ ──────▶ │  │ Station agent  │ ─────────────▶ │  Student container   │              │
 │  (backend)   │ ◀────── │  │ (this repo)    │                │  code + lab-sdk      │              │
 └──────────────┘ /events │  └────────────────┘                └──────────┬───────────┘              │
                          │                                               │ SDK commands             │
                          │                                    ┌──────────▼───────────┐              │
                          │                                    │  Robot driver        │ ──▶ Robot    │
                          │                                    │  (safety limits)     │   (later)    │
                          │                                    └──────────────────────┘              │
                          └─────────────────────────────────────────────────────────────────────────────┘
```

- There is **one backend** for the lab and **one station agent per robot**.
- **A new container for every Run.** Each time a student presses Run, the agent starts a fresh container with their code and deletes it when the program ends. Nothing carries over from one run to the next.
- **The container is locked down:** no internet, no direct hardware access, not root, read-only, with CPU, memory and time limits.
- **The robot isn't reset between runs**, only stopped. A full reset happens at the end of each session.

---

## The finished repo

When everything is built, `lab-station` runs on every robot's computer: a Raspberry Pi 5 for the Robotic Arm and Maze Robot stations, and a Jetson Orin Nano Super on each Self-Driving Vehicle. Every station does the following:

- **Runs student code safely:** a fresh container for every run, with no internet, no direct hardware access, not root, read-only, and CPU, memory and time limits. The container is always cleaned up.
- **Drives the robot through a trusted driver:** a ROS 2 driver owns the hardware and enforces safety limits (speed, joint angles, a geofence for vehicles, timeouts, and stopping if communication is lost). Student code can only send requests to it. There is one driver per track:
  - **Robotic Arm:** the follower arm's joints and gripper, homing, recording and replaying moves from the leader arm (imitation learning), and a tidy-up routine that uses the depth camera to put objects back.
  - **Maze Robot:** an mBot2 bridge with driving, sensors and returning to the start spot.
  - **Self-Driving Vehicle:** steering and throttle (through an Arduino Nano motor controller that stops on its own if commands stop), LiDAR, camera, navigation (Nav2) and driving back onto its wireless charging pad.
- **Resets itself after every session:** stop the program, then reset the robot, reset the surroundings, charge if needed, and verify with the overhead camera and markers. Each step is retried before the station asks for help (needs attention).
- **Charges itself:** vehicles drive back onto their wireless charging pads and mBot2s park on theirs. Battery and temperature are reported, and a low battery blocks bookings.
- **Checks and heals itself:** a self-test after boot and every morning, a heartbeat to the backend, and automatic restarts. A hardware watchdog and a read-only system mean a reboot always comes back clean.
- **Speaks the Station API** (see below), which grows to include `/selftest` and sensor events.
- **Keeps the mock station** for development, including simulated failures (failed reset, low battery, station going offline), so the backend's handling can be tested without hardware.

---

## What to build

### Milestone 1: mock station

| # | Feature | Details |
|---|---|---|
| 1 | **Agent app** | Python + FastAPI app implementing the Station API below. |
| 2 | **Run code in a container** | `/run` starts a new Docker container from the student image (Python + `lab-sdk` in mock mode) with the code inside. |
| 3 | **Container limits** | No network, non-root user, read-only filesystem, memory cap, CPU cap, time limit. |
| 4 | **Stream output** | Send the program's stdout and stderr to the backend as `/events`, line by line, while it runs. |
| 5 | **Stop** | `/stop` kills the container immediately. |
| 6 | **End of run** | Report how the run ended (finished, stopped, error, timeout) and the exit code. Always clean up the container. |
| 7 | **Reset (mock)** | `/reset` simulates a reset: report each step and the result. |
| 8 | **Status + heartbeat** | `/status` reports the station state. Send a heartbeat event every few seconds. |
| 9 | **Failure simulation** | Settings to fake problems (reset fails, station goes offline, low battery), so the backend's handling can be tested. |
| 10 | **Student container image** | A Dockerfile for the image student code runs in (Python + `lab-sdk`). |

### Later (when hardware arrives)

- Real robot driver for the **robotic arm** (ROS 2), with safety limits enforced in the driver
- Real reset routines: send the arm home, return objects to their spots, check with the overhead camera
- Robot drivers for the **mBot2** and the **self-driving vehicle**, including docking and charging
- Battery and temperature reporting
- Hardware watchdog and automatic restart on boot

---

## Station API (used by `lab-server`)

Draft. Agree on any change with the `lab-server` side before building it. The mock station and the real stations must use **exactly this API**.

| Method | Path | Body | Purpose | Returns |
|---|---|---|---|---|
| POST | `/run` | `{run_id, code, limits: {timeout_s, memory_mb}}` | Start a new container with this code | `{accepted: true}` or `{accepted: false, reason}` |
| POST | `/stop` | `{run_id}` | Kill the running container | `{ok}` |
| POST | `/reset` | `{kind: "home" \| "full"}` | `home` = robot to start position (mid-session button). `full` = complete end-of-session reset | `{accepted}`; progress comes as events |
| GET | `/status` | — | Current state | `{station_id, robot_type, state, version, battery?, temperature?}` |
| WS | `/events` | — | Live events to the backend | see below |

**States:** `available`, `running`, `resetting`, `charging`, `needs_attention`, `offline`

**Events** (JSON, one per message):

```json
{"type": "heartbeat", "state": "available", "time": "2026-11-10T15:00:00Z"}
{"type": "output", "run_id": "...", "stream": "stdout", "text": "Moving joint 1...\n"}
{"type": "run_ended", "run_id": "...", "reason": "finished | stopped | error | timeout", "exit_code": 0}
{"type": "reset_progress", "step": "stop | robot | environment | verify", "status": "ok | failed"}
{"type": "reset_done", "ok": true}
{"type": "fault", "message": "..."}
```

---

## Tech stack

| Tech | Used for |
|---|---|
| **Python 3.12 + FastAPI** | The agent and its API |
| **Docker + Docker SDK for Python** | Starting, limiting and killing student containers |
| **WebSockets** | Sending events to the backend |
| **pytest** | Tests |
| **ROS 2 Jazzy** (later) | Talking to the robot driver |

---

## Structure

One codebase runs on all 10 stations. The `agent/` is the same everywhere; only the driver changes by track.

```
lab-station/
├── agent/                the station program, the same on every station
│   ├── main.py           FastAPI app (Station API)
│   ├── runner.py         start / stop / clean up student containers
│   ├── events.py         event stream to the backend
│   ├── reset.py          reset pipeline (mock first)
│   └── config.py         station id, robot type, limits, failure simulation
├── drivers/              one folder per track; only the station's own driver is loaded
│   ├── arm/              Robotic Arm: SO-ARM101 joints, gripper, homing (ROS 2)
│   ├── mbot/             Maze Robot: mBot2 bridge, driving, sensors
│   └── vehicle/          Self-Driving Vehicle: steering, throttle, LiDAR, Nav2, docking
├── images/
│   └── student/Dockerfile   image student code runs in
├── tests/
├── pyproject.toml
└── README.md
```

- **Picking the driver:** each station's config sets `robot_type` to `arm`, `mbot` or `vehicle` (the same ids the backend uses), and the agent loads only that driver.
- **Installing only what a station needs:** each track's dependencies (ROS packages, Nav2, CUDA) are optional installs, for example `pip install -e ".[mbot]"`, so an mBot station never installs the arm or vehicle software.
- **Why one repo:** a fix to the agent (run, stop, reset, heartbeats) reaches every station at once.

---

## Getting started

_To be filled in once the project is set up (Python version, Docker, how to run the mock station)._

---

## Ground rules

- All changes go through a **pull request** and are reviewed before merging.
- Keep PRs small: one feature or fix each.
- **Never commit secrets.** This repo is public.
- **Safety rule:** student code must never get direct access to hardware or the network. Never weaken the container limits without a review.
- Changes to the Station API must be agreed with the `lab-server` side and updated in this README.
