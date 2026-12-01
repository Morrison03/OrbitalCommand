# 🛰️ Orbital Command

**An interactive Android satellite mission-control simulator built with Kotlin and Jetpack Compose.**

Orbital Command brings satellite monitoring, fault response, and robotic servicing into a single mobile interface. Operators can monitor a simulated satellite fleet, inspect telemetry and mission alerts, deploy **SERVICER-01**, and carry out component-level repairs using an interactive 3D satellite model and an onboard point-of-view (POV) camera.

> **Project status:** Active development / portfolio project. Satellite telemetry, orbital motion, faults, and repair scenarios are simulated; the app is not connected to operational spacecraft.

<!-- HERO IMAGE: Replace this entire blockquote after adding docs/media/screenshots/fleet-dashboard.png. -->
> **📸 HERO SCREENSHOT — Fleet dashboard**  
> *Space reserved for the main app screenshot.*  
> `docs/media/screenshots/fleet-dashboard.png`

## Overview

Orbital Command explores what a touch-first satellite operations console could look like on Android. Its three primary views follow the operator's workflow:

| View | Purpose |
| --- | --- |
| **Fleet** | Monitor satellites, telemetry, diagnostics, faults, and mission alerts. |
| **Operations** | Inspect servicing work orders, dock SERVICER-01, navigate repair faces, and perform maintenance. |
| **Mission History** | Review recorded mission events and servicing activity. |

## Key Features

- **Multi-satellite telemetry:** Live simulated readings, individual satellite selection, subsystem health, and telemetry history.
- **Interactive satellite visualization:** Touch-driven 3D model inspection, including horizontal and vertical rotation.
- **Fault simulation and mission alerts:** Trigger faults, observe diagnostics and alerts, and use **Inspect** to navigate to the relevant operational view.
- **Communication loss and recovery:** Simulated link interruptions with stale telemetry and subsequent recovery.
- **Robotic servicing:** Assign repair work, approach and dock **SERVICER-01**, grip a docking rail, and move between service faces.
- **Onboard servicer POV:** Docking camera, robotic arm and tool animations, and context-sensitive camera positioning.
- **Component-level maintenance:** Interactive workflows for service-panel screws and components such as solar arrays, the communications dish, thermal equipment, and payload hardware.
- **Mission persistence:** Restore saved simulation, docking, camera, and repair progress after reopening the app.
- **Mission clock controls:** Live elapsed-time behavior, with a Pause / Resume control designed to preserve paused time across restarts.
- **Android notifications:** Local fault and mission-event notifications with navigation into the app.

## App Screenshots

*These are intentional placeholders, not broken image links. Each slot will be replaced as screenshots are captured.*

### 1. Satellite Monitoring

<!-- SCREENSHOT 01 -->
> **📸 SCREENSHOT — Satellite telemetry and diagnostics**  
> *Space reserved for live telemetry, the selected satellite, and subsystem health.*  
> `docs/media/screenshots/satellite-telemetry.png`

<!-- SCREENSHOT 02 -->
> **📸 SCREENSHOT — Interactive 3D satellite**  
> *Space reserved for the satellite model in the Fleet view.*  
> `docs/media/screenshots/interactive-satellite.png`

### 2. Faults and Mission Alerts

<!-- SCREENSHOT 03 -->
> **📸 SCREENSHOT — Active fault and Mission Alerts**  
> *Space reserved for an active fault, alert severity, and the Inspect control.*  
> `docs/media/screenshots/mission-alerts.png`

<!-- SCREENSHOT 04 -->
> **📸 SCREENSHOT — Android fault notification**  
> *Space reserved for a notification received on an Android device.*  
> `docs/media/screenshots/fault-notification.png`

### 3. Repair and Servicing Operations

<!-- SCREENSHOT 05 -->
> **📸 SCREENSHOT — Operations overview**  
> *Space reserved for work orders and servicing controls.*  
> `docs/media/screenshots/operations-overview.png`

<!-- SCREENSHOT 06 -->
> **📸 SCREENSHOT — SERVICER-01 docked**  
> *Space reserved for the secured rail grip and docked satellite model.*  
> `docs/media/screenshots/servicer-docked.png`

<!-- SCREENSHOT 07 -->
> **📸 SCREENSHOT — SERVICER-01 POV**  
> *Space reserved for the onboard camera, robotic arms, selected tool, and status readout.*  
> `docs/media/screenshots/servicer-pov.png`

<!-- SCREENSHOT 08 -->
> **📸 SCREENSHOT — Component repair**  
> *Space reserved for a service-panel or solar-array repair in progress.*  
> `docs/media/screenshots/component-repair.png`

### 4. Mission History and Simulation Controls

<!-- SCREENSHOT 09 -->
> **📸 SCREENSHOT — Mission History**  
> *Space reserved for fault, communication, and repair event history.*  
> `docs/media/screenshots/mission-history.png`

<!-- SCREENSHOT 10 -->
> **📸 SCREENSHOT — Pause / Resume Simulation**  
> *Space reserved for the simulation controls and elapsed mission clock.*  
> `docs/media/screenshots/simulation-controls.png`

## Video Demonstrations

Short GIFs can be embedded directly in a GitHub README. Longer MP4 recordings are better linked as videos to avoid an overly large repository.

<!-- DEMO 01 -->
> **🎥 DEMO — Live telemetry and satellite interaction**  
> *Space reserved for a short recording of telemetry updates, satellite selection, and touch rotation.*  
> `docs/media/demos/telemetry-and-3d.gif`

<!-- DEMO 02 -->
> **🎥 DEMO — Fault detection and Inspect navigation**  
> *Space reserved for triggering a fault, viewing an alert, and opening the appropriate page.*  
> `docs/media/demos/fault-alert-navigation.gif`

<!-- DEMO 03 -->
> **🎥 DEMO — SERVICER-01 approach and docking**  
> *Space reserved for approach, rail grip, and docked POV.*  
> `docs/media/demos/servicer-docking.gif`

<!-- DEMO 04 -->
> **🎥 DEMO — Robotic component repair**  
> *Space reserved for tool selection, arm movement, component removal or replacement, and repair confirmation.*  
> `docs/media/demos/component-repair.gif`

<!-- DEMO 05 -->
> **🎥 DEMO — Communication loss and recovery**  
> *Space reserved for a link outage, frozen readings, and restored telemetry.*  
> `docs/media/demos/link-recovery.gif`

<!-- DEMO 06 -->
> **🎥 DEMO — Mission restoration and Pause / Resume**  
> *Space reserved for closing and reopening a docked mission, restoring the POV, and confirming paused time stays frozen.*  
> `docs/media/demos/state-restoration.gif`

## How a Servicing Mission Works

1. **Monitor** the fleet and identify a fault or damaged component.
2. **Inspect** the alert and open the relevant satellite or repair operation.
3. **Prepare** the repair work order and assign SERVICER-01.
4. **Approach and dock** with the target satellite; secure the rail grip.
5. **Navigate** to the required service face using the 3D model and POV camera.
6. **Repair** the affected component with the available tools and interactions.
7. **Verify** the repaired state and review the resulting mission events.

## Tech Stack

| Area | Technology / approach |
| --- | --- |
| Language | **Kotlin** |
| Android UI | **Jetpack Compose**, Material 3 |
| Architecture | ViewModel-managed UI state and reactive state updates |
| Simulation | Local satellite telemetry, orbit, communication, fault, and repair simulation |
| 3D interface | Interactive satellite geometry and a 3D servicer POV with model assets |
| Persistence | Locally saved mission snapshots, including servicing and time state |
| Notifications | Android local notifications and notification-driven app navigation |
| Tests | Kotlin/JUnit unit tests and Android instrumentation tests |
| Build | Gradle / Android Studio |

### Source Layout

```text
app/src/
├── main/
│   ├── assets/             # 3D models and application assets
│   └── java/com/example/orbitalcommand/
│       ├── model/          # Satellite, docking, repair, and camera models
│       ├── notifications/  # Local notification handling
│       ├── persistence/    # Mission state storage
│       ├── simulation/     # Satellite simulation logic
│       ├── ui/             # Compose dashboard and 3D interfaces
│       └── viewmodel/      # Simulation and UI orchestration
├── test/                   # Local unit tests
└── androidTest/            # Device / emulator tests
```

*This is a simplified structural overview; the repository contains additional files and packages.*

## Getting Started

### Requirements

- Android Studio with a compatible Android SDK installed.
- A configured Android emulator or an Android device with USB debugging enabled.
- Internet access during the initial Gradle dependency sync.

### Clone and Open

```bash
git clone https://github.com/Morrison03/OrbitalCommand.git
cd OrbitalCommand
```

Open the project folder in Android Studio, allow Gradle to sync, select an Android emulator or device, and click **Run**.

### Build and Test on Windows

```powershell
.\gradlew.bat assembleDebug
.\gradlew.bat testDebugUnitTest
```

To run connected instrumentation tests with an emulator or device available:

```powershell
.\gradlew.bat connectedDebugAndroidTest
```

On Android 13 and later, grant notification permission if you want fault and mission notifications to appear.

## Implementation Notes

- **Simulation, not live telemetry:** Mission data and events originate from the local simulator, not real satellites.
- **Notifications:** The current notification system is local to Android. Background delivery depends on the app process remaining active. Cloud push delivery after full process termination would require a remote event source and a service such as Firebase Cloud Messaging.
- **Persistence:** Saved mission state is intended to survive app restarts. Features such as docked-camera restoration and Pause / Resume should be checked on a physical device or emulator before being marked fully verified.
- **Repair visuals:** 3D and POV sequences represent interactive simulation of maintenance tasks, not real spacecraft control or flight-certified procedures.

## Testing and Media Capture Checklist

Check these items as each screenshot or recording is captured and its behavior is verified:

- [ ] Capture the main Fleet dashboard and live telemetry.
- [ ] Demonstrate horizontal and vertical satellite rotation.
- [ ] Trigger a fault and capture a Mission Alert.
- [ ] Confirm **Inspect** on a repair alert opens Operations.
- [ ] Capture an Android fault or mission notification.
- [ ] Record communication loss, stale telemetry, and recovery.
- [ ] Record SERVICER-01 approach, docking, and rail grip.
- [ ] Record Port / Starboard servicing movement and POV changes.
- [ ] Capture robotic arm and tool interaction during a repair.
- [ ] Demonstrate a completed component replacement and updated diagnostics.
- [ ] Capture Mission History after a fault and a completed repair.
- [ ] Verify the docked camera and repair progress restore after restarting.
- [ ] Verify Pause / Resume freezes time, including while the app is closed.
- [ ] Verify local unit tests and an Android build pass.
- [ ] Replace all screenshot and demo placeholders with real media.

## Roadmap

- [ ] Expand fault scenarios, telemetry charts, and mission analytics.
- [ ] Improve robotic servicing animations and repair interactions.
- [ ] Expand automated and controller-driven servicing workflows.
- [ ] Add cloud-backed push notifications for alerts when the simulator is not running locally.
- [ ] Increase automated test coverage for persistence, notifications, and repair workflows.

## Media Folder Convention

```text
docs/
└── media/
    ├── screenshots/
    │   └── (PNG screenshots go here)
    └── demos/
        └── (GIFs or linked demonstration videos go here)
```

**When an image is ready**, replace its placeholder blockquote with Markdown such as:

```markdown
![Orbital Command Fleet dashboard](docs/media/screenshots/fleet-dashboard.png)
```

For a GIF, use the same syntax with the corresponding `.gif` path. For longer MP4 files, upload or host the recording and link it with `[Watch the demonstration](VIDEO_URL)`.

---

**Orbital Command** is a personal Android engineering project exploring real-time simulation, interactive 3D interfaces, persistence, and human-in-the-loop robotic satellite servicing.
