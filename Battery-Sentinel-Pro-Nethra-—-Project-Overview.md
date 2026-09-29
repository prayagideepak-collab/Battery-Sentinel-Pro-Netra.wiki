# Battery Sentinel Pro Nethra

Battery Sentinel Pro Nethra is an Android battery intelligence and monitoring application.

The project is focused on real-time battery monitoring, battery-saving optimization, thermal monitoring, charging and discharging intelligence, battery history, device/application monitoring, permissions, activity logging, and verified software updates.

---

## Project Status

**Current stage:** Zero-based UI and architecture rebuild

**Release status:** Development / Pre-release

**Production status:** Not production-ready

The current priority is to establish a stable, clear, responsive, and fully functional UI connected to real application data.

A feature is not considered complete simply because backend code exists. The feature must also expose its state and controls through the appropriate UI and produce a real result.

---

# 1. Core Mission

The primary mission of Nethra is:

> Monitor the device battery using real Android capabilities, understand charging and discharging behaviour, detect thermal conditions, provide battery-saving protection where Android permits it, and present the resulting information clearly to the user.

Nethra must always prefer truthful system information over simulated or estimated information.

If Android does not provide a particular value or control, the application must clearly report that limitation.

---

# 2. Application Pillars

## 2.1 Real-Time Battery Monitoring

Nethra monitors available Android battery telemetry:

- Battery percentage
- Charging state
- Temperature
- Voltage
- Current
- Charging power
- Charging speed

Possible states include:

- Charging
- Full
- Discharging
- Not charging
- Unknown
- Unavailable

Unavailable values must never be replaced with fake values.

---

## 2.2 Maximum Battery Saving

Nethra is designed to keep its own monitoring workload lightweight.

The application should:

- Avoid unnecessary polling
- Reduce optional background work
- Adapt polling when the screen is off
- Adapt optional work during Android Power Saver mode
- Avoid excessive database writes
- Perform lightweight maintenance where appropriate

The application must not claim that it can directly control another application's battery consumption unless Android actually provides that capability.

---

## 2.3 Thermal Sentinel

The core thermal target is:

**Keep the monitored battery/device temperature below 40°C where possible.**

Preferred recovery target:

**Approximately 39.5°C**

Nethra should detect thermal conditions and display them clearly.

Example states:

- Normal
- Warm
- High
- Thermal Alert
- Unavailable

Protective actions must be limited to capabilities actually available through Android.

---

## 2.4 Charging Intelligence

The Charging section provides:

- Battery percentage
- Charging state
- Voltage
- Current
- Charging power
- Charging speed
- Charging target
- Charging ETA
- Charging session information
- Android-reported full/charging state

### Charging classification

| Power | Classification |
|---:|---|
| < 5 W | Slow |
| 5 W to < 10 W | Normal |
| 10 W to 20 W | Fast |
| > 20 W | Ultra Fast |

Power should be calculated from real Android voltage/current information when available.

---

## 2.5 Discharging Intelligence

The Discharging section provides:

- Current battery percentage
- Temperature
- Voltage
- Current
- Power
- Discharge rate
- Estimated remaining time
- Recent discharge trend

Discharge estimates should be based on observed battery history.

If insufficient data exists, Nethra must display an appropriate calculating/unavailable state.

---

## 2.6 Battery Health

Battery Health analyses available historical information.

Possible information includes:

- Health analysis
- Temperature history
- Maximum temperature
- High-temperature events
- Deep-discharge events
- High battery-state events
- Charging behaviour

Nethra must not invent a battery-health percentage when Android or stored history does not provide sufficient information.

---

## 2.7 Battery History

Meaningful battery snapshots are stored locally.

Historical records may contain:

- Timestamp
- Battery percentage
- Charging state
- Temperature
- Voltage
- Current
- Charging power
- Charging speed

Current retention requirements:

- Up to 30 days
- Maximum 10,000 records

Old records may be automatically removed according to the retention policy.

---

## 2.8 Activity Graph

The Activity Graph displays real historical data.

Primary graphs:

- Battery percentage
- Temperature
- Charging power

Possible time ranges:

- 1 hour
- 6 hours
- 24 hours
- 7 days
- 30 days

The UI must clearly distinguish between:

- Loading
- Available data
- Insufficient data
- No data
- Unavailable data

No artificial graph values are permitted.

---

## 2.9 Device Monitoring

The Devices section monitors Bluetooth devices where Android exposes the required information.

Possible information:

- Device name
- Device type
- Pairing state
- Connection state
- Battery percentage
- Bluetooth profile
- Other available telemetry

If a connected device does not expose its battery percentage through Android:

**Battery: Unavailable**

must be displayed.

---

## 2.10 Application Monitoring

The Applications section can provide:

- Installed applications
- Application name
- Package name
- Application category
- Usage information
- Foreground time
- Last-used information
- Running/activity state

Usage Access is required for usage statistics.

Per-application battery attribution must only be shown when a trustworthy Android-supported source exists.

---

## 2.11 Permissions and System Access

Permissions must be functional.

The UI must never contain a permission button that does nothing.

Potential system access includes:

- Notifications
- Nearby Bluetooth devices
- Usage Access
- Battery optimization
- Write Settings / brightness control
- Other special Android access where actually required

Each permission should display:

- Current state
- Why it is required
- Whether it is required or optional
- Real action to grant/access it

After the user returns from Android Settings, Nethra should refresh the permission state.

---

# 3. Main UI Navigation

The primary navigation consists of:

1. Dashboard
2. Charging
3. Discharging
4. Monitoring
5. Devices
6. Activity Graph
7. Settings
8. Activity Log

Settings and Activity Log must remain directly accessible.

---

# 4. Dashboard

The Dashboard is the main live control center.

It should provide a concise overview of:

### Battery

- Percentage
- Charging state
- Voltage
- Current
- Power

### Thermal Sentinel

- Current temperature
- Thermal state
- Thermal target
- Warning state when required

### Charging Intelligence

- Charging power
- Charging speed
- Target
- ETA

### Battery Protection

- Active / Standby
- Current protection reason

### Monitoring

- Application monitoring
- Bluetooth monitoring
- History recording
- Polling mode

### Activity

A preview of recent battery/temperature activity with access to the full Activity Graph.

---

# 5. Charging Screen

The Charging screen is dedicated to charging information.

It should show:

```text
Battery
Charging State
Voltage
Current
Power
Charging Speed
Target
ETA
Charging Session