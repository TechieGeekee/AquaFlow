<p align="center">
  <img src="docs/cover.webp" width="100%" alt="AquaFlow: spots leaks in village water networks and assigns a mechanic">
</p>

In many villages, a leaking pipe is only found when someone's tap runs dry. **AquaFlow finds the leaking section by itself, raises an alert and gives the job to a mechanic.**

It was built for the Ministry of Jal Shakti problem statement 25241, on helping Gram Panchayats look after piped water with low-cost digital tools. It's a working prototype: a simulator stands in for the real pipes and sensors.

## The two halves

**The simulator** is a desktop app that acts as the water network. Open and close valves and taps, change the water level and quality, and add leaks to any pipe.

**The dashboard** is a website that shows what's happening right now. There's a view for admins and one for mechanics.

```mermaid
flowchart LR
  A[Simulator] -- valves, sensors, leaks --> B[(Firebase)]
  B -- live updates --> C[Dashboard]
  C -- alert and job --> D[Mechanic]
```

## What it does

- Raises leak alerts live and keeps a history of them
- Shares repair jobs fairly between mechanics
- Tracks tank level, flow, pH, turbidity and salinity
- Lets mechanics see their jobs and mark them done
- Runs offline too: without Firebase, the simulator and dashboard still open

## How it finds a leak

It closes the network one section at a time and watches whether water is still being lost.

1. Close the pipe at **B**. Still losing water? The leak is between A and B.
2. If not, close at **C** and check between B and C.
3. Carry on to the last tap. The section that loses water is the one to repair.

## Run it

You need Python 3.10.

```bash
git clone https://github.com/TechieGeekee/AquaFlow.git
cd AquaFlow
python -m venv .venv
.venv\Scripts\activate        # macOS and Linux: source .venv/bin/activate
pip install -r requirements.txt -r water-monitoring-dashboard/requirements.txt
```

Start the simulator:

```bash
cd simulation
python simulator.py
```

Start the dashboard in a second terminal, then open <http://localhost:5050>:

```bash
cd water-monitoring-dashboard
python app.py
```

| Demo login | Username | Password |
| --- | --- | --- |
| Admin | `admin` | `WaterMonitor2024!` |
| Mechanic | `M001` | `mechanic001` |

> [!WARNING]
> These logins are public. Change them, set `SECRET_KEY` and turn off debug mode before you put the dashboard online.

## Connect Firebase

The simulator and dashboard talk to each other through a Firebase Realtime Database.

1. Create a project in the [Firebase console](https://console.firebase.google.com) and add a **Realtime Database** in locked mode.
2. Go to **Project settings > Service accounts** and choose **Generate new private key**.
3. Save the file as `serviceAccountKey.json` in the main folder. Git ignores it, so it won't be uploaded. [`serviceAccountKey.example.json`](serviceAccountKey.example.json) shows the format.
4. Set `FIREBASE_DB_URL` to your database address, for example `https://your-project-default-rtdb.firebaseio.com`.

## Where things are

```
simulation/                    Desktop simulator
water-monitoring-dashboard/    Flask website: pages, alerts, live updates
```

## Next up

- [ ] Read from real sensors
- [ ] A phone-friendly page for mechanics
- [ ] Warn about likely leaks before they happen
- [ ] Photos of finished repairs

## License

[MIT](LICENSE)

---

<p align="center">Made by <a href="https://github.com/TechieGeekee">TechieGeekee</a> · <a href="https://www.linkedin.com/in/abhinavkoolath">LinkedIn</a></p>
