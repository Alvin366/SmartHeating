# Office Heating Automation Plan - Valiug Home

**Document Version**: 1.0
**Created**: 2025-10-28
**Platform**: Home Assistant Yellow with CM4 board
**Zigbee Network**: Zigbee2MQTT on Channel 11

---

## Executive Summary

This document outlines a comprehensive automated heating system for the office area that leverages existing sensors, thermostats, and smart devices. The system implements intelligent temperature control with presence detection, outdoor temperature compensation, and work-from-home calendar integration.

---

## 1. Hardware & Available Sensors

### Office Temperature Control Devices
- **MoesThermostatOffice01** (Zigbee2MQTT)
  - Controls underfloor heating valve (open/close)
  - Can command AC unit for heating
  - Capable of reading room temperature
  - Supports valve control and AC heating modes
  - Current Mode: Smart temperature control

- **PresenceSensorOffice01** (Zigbee2MQTT)
  - Motion/presence detection
  - Luminosity sensor
  - Temperature sensor (room temperature)
  - Update frequency: Real-time

- **DoorSensorOffice01** (Zigbee2MQTT)
  - Door open/closed detection
  - Used to determine if room is sealed

### Environmental Data Sources
- **GW2000A** (Outdoor Weather Station)
  - Outdoor temperature
  - Humidity
  - Wind speed
  - Atmospheric pressure

- **Office Shutter Position** (via existing automation)
  - Window covering indicator
  - Affects heating efficiency

### Auxiliary Heating Device
- **YETI Device** (Hallway AC/Heater)
  - Located in hallway
  - Can provide fast supplemental heating
  - Use case: When presence detected and door is open

### Existing Infrastructure
- **Mosquitto MQTT Broker** (for Zigbee2MQTT messages)
- **Home Assistant Calendar Integration** (Google Calendar ready)
- **Input Boolean/Number Controls** (already configured for HVAC)
- **Temperature Controller Sensors** (MQTT-based)

---

## 2. System Architecture

### Control Flow Overview

```
┌─────────────────────────────────────────────────────┐
│                 INPUT SENSORS                        │
├─────────────────────────────────────────────────────┤
│ • PresenceSensorOffice01 (presence, temp)           │
│ • DoorSensorOffice01 (door state)                   │
│ • GW2000A (outdoor temp)                            │
│ • MoesThermostatOffice01 (room temp feedback)       │
│ • Office Shutter Position                           │
│ • Calendar Events                                   │
└────────────────┬────────────────────────────────────┘
                 │
                 ▼
        ┌────────────────────┐
        │  LOGIC ENGINE      │
        │ (Automations YAML) │
        └────────────────────┘
                 │
    ┌────────────┼────────────┐
    ▼            ▼            ▼
┌─────────┐ ┌──────────┐ ┌────────────┐
│  Mode   │ │Conditions│ │Temperature │
│ Manager │ │ Checking │ │  Control   │
└────┬────┘ └────┬─────┘ └──────┬─────┘
     │           │              │
     └───────────┼──────────────┘
                 ▼
      ┌──────────────────────┐
      │  HEATING DEVICES     │
      ├──────────────────────┤
      │ • Moes Thermostat    │
      │ • YETI Heater        │
      │ • Underfloor Heating │
      └──────────────────────┘
```

---

## 3. Heating Automation Use Cases

### 3.1 Primary Heating Scenario (Main Use Case)

**Trigger**: Person present in office for > 5 minutes

**Conditions**:
- Room temperature < 21°C (target)
- Outdoor temperature < Room temperature
- Manual override not active
- Calendar preheating enabled (optional)

**Actions**:
1. **If door is CLOSED (room sealed)**:
   - Activate underfloor heating via MoesThermostat
   - Set target temperature to 21°C
   - Use AC heating if available (more efficient)
   - Monitor room temperature continuously

2. **If door is OPEN (room not sealed)**:
   - Activate YETI hallway heater for fast heating
   - Activate underfloor heating (lower priority)
   - Set more aggressive target (22°C to compensate for heat loss)
   - Monitor door sensor; reduce heating if door remains open >15min

**Exit Conditions**:
- Room temperature reaches target + tolerance (21.5°C)
- No presence detected for > 15 minutes
- Outdoor temperature exceeds room temperature

---

### 3.2 Calendar-Based Preheating

**Trigger**: Google Calendar event detected with "office" or "work" keyword

**Timeline**:
- **30 minutes before event**: Start preheating to target temperature
- **At event start**: System is at comfortable temperature
- **At event end**: Resume normal heating logic (presence-based)

**Actions**:
- Engage heating system even if no presence detected yet
- Set target to 21°C
- Log preheating activity

---

### 3.3 Work-From-Home Check-in

**Manual Action**: User creates calendar entry via dashboard

**Process**:
1. User clicks "Working From Home Tomorrow" button on dashboard
2. System creates calendar entry for tomorrow (09:00 - 17:00)
3. Tags entry with "office" and "wfh" keywords
4. Preheating automatically engages 30 min before calendar time

**Benefits**:
- Proactive room preparation
- Room comfortable by work start time
- Visual confirmation of scheduled work

---

### 3.4 Away Mode

**Trigger**: No presence for > 15 minutes & time outside work hours

**Actions**:
- Reduce target temperature to 18°C (away_temperature)
- Keep underfloor heating passive (low)
- Disable YETI heater
- Switch to economy mode

---

### 3.5 Weather Compensation with Forecast

**Data Sources**:
- **Current Conditions**: GW2000A (local weather station)
- **Forecast**: Meteorologisk institutt (Met.no) integration
  - 7-day forecast
  - Hourly breakdown for next 48 hours
  - Temperature, precipitation, wind

**Trigger**: Continuous monitoring + hourly forecast refresh

**Logic**:
```
IF outdoor_temp < room_temp:
    heating_benefit = room_temp - outdoor_temp
    increase_heating_intensity()

    // Look ahead: if warming expected in 2 hours
    IF forecast_temp_in_2h > current_outdoor:
        reduce_intensity_by_20%  // Less aggressive heating
    ELSE IF cooling_expected:
        increase_intensity_by_10%  // More aggressive

ELSE IF outdoor_temp > room_temp:
    reduce_heating_intensity()
    consider_opening_shutter_for_passive_heating()

    // Check forecast for sustained warmth
    IF forecast_shows_sustained_warmth(6h):
        disable_heating()
        open_shutter_for_passive_solar()
```

**Adjustment Range**: -2°C to +2°C on target temperature

**Forecast-Based Preheating**:
- If forecast shows temperature drop before next calendar event
- Increase preheat duration by 10-15 minutes
- Notify user: "Cold front expected, extended preheating scheduled"

---

### 3.6 Smart Notifications & Human Intervention

**Trigger**: System conditions require user action

**Notification Scenarios**:

#### A. Close Window Notification
**When**:
- Door open continuously for > 10 minutes
- Room losing heat faster than heating can compensate
- Room temp dropping despite heating active
- Door open + outdoor temp < 5°C

**Message**:
```
"⚠️ Office Window Issue
Close the office door for efficient heating
Current: 18°C | Target: 21°C | Heat Loss: High"
```
**Action Button**: "Door Closed" (confirms action)

#### B. Open Door for Fast Heating
**When**:
- Presence detected + room cold (< 18°C)
- Door closed + heating needs 20+ min to reach target
- YETI heater available
- Outdoor temp within reasonable range (> 5°C)

**Message**:
```
"⚡ Fast Heating Available
Open office door to use hallway YETI heater for 2 minutes
Will reach 21°C 5 minutes faster!"
```
**Action Button**: "Door Opened" (confirms action)

#### C. Manual Window Control
**When**:
- Forecast shows sustained warm outdoor temp
- Room temp > target by 2°C
- Passive solar heating could help
- Shutter is closed

**Message**:
```
"☀️ Passive Heating Opportunity
Open office shutter/window? Forecast: 18°C, sunny
Could reduce heating need by 40%"
```
**Action Buttons**: "Open Shutter" / "Keep Closed"

#### D. Heating System Events
**Logged Notifications** (appear in dashboard event log):

**Heating Started**:
```
"🔥 Heating Activated
Presence detected | Mode: Heat to 21°C | Door: Closed"
```

**Heating Stopped**:
```
"❄️ Heating Deactivated
Target temp reached | Current: 21.2°C | Mode: Idle"
```

**Away Mode Activated**:
```
"🚪 Away Mode On
No presence for 15 min | Target: 18°C | Mode: Away"
```

**Calendar Preheating Started**:
```
"📅 Preheating for Meeting
Meeting starts 09:00 | Preheat starts 08:30 | Target: 21°C"
```

**Preheat Complete**:
```
"✅ Room Ready
Meeting starts in 30 min | Current: 21.1°C | Comfortable"
```

#### E. Critical Alerts
**Sent via Phone Notification** (immediate, not just logging):

**Heating Failure**:
```
"⛔ Heating System Error
Thermostat not responding | Check Zigbee connection
Manual intervention needed"
```

**Temperature Spike**:
```
"🔥 Overheating Detected
Room: 25°C | Target: 21°C | Shutting down heating
Check for external heat source"
```

**Sensor Failure**:
```
"❌ Sensor Offline
Office temperature sensor not responding for 10 min
Check device status in Zigbee2MQTT"
```

---

## 4. Automation Implementation Details

### 4.1 Core Automations Required

#### A. Presence Detection & Heating Activation
- **File**: `automations_office_heating_main.yaml`
- **Trigger**: PresenceSensorOffice01 motion detected
- **Duration**: Presence must be sustained > 5 minutes
- **Actions**:
  - Start heating sequence based on door state
  - Activate appropriate device (thermostat/YETI)
  - Set initial target temperature

#### B. Temperature Monitoring & Adjustment
- **File**: `automations_office_heating_climate.yaml`
- **Trigger**: Room temperature changes OR target temperature changes
- **Frequency**: Check every 2 minutes
- **Actions**:
  - Adjust heating intensity via Moes thermostat
  - Monitor for target achievement
  - Apply weather compensation

#### C. Door State Monitoring
- **File**: `automations_office_heating_door.yaml`
- **Trigger**: DoorSensorOffice01 state change
- **Actions**:
  - Switch heating strategy (sealed room vs open)
  - Activate/deactivate YETI heater
  - Adjust temperature targets

#### D. Calendar Integration
- **File**: `automations_office_heating_calendar.yaml`
- **Trigger**: Calendar event added/modified for next day
- **Check Time**: Daily at 22:00 (evening check)
- **Actions**:
  - Identify office-related events
  - Calculate preheating start time
  - Schedule preheating activation

#### E. Calendar Preheating Activation
- **File**: `automations_office_heating_preheat.yaml`
- **Trigger**: Time-based (30 min before calendar event)
- **Actions**:
  - Start heating system
  - Set target to 21°C
  - Log preheating event

#### F. Work-From-Home Check-in
- **File**: `scripts_office_wfh_checkin.yaml` (Script)
- **Manual Trigger**: Dashboard button
- **Actions**:
  - Create calendar entry for next day
  - Set tags/keywords: "office", "wfh"
  - Confirmation notification

#### G. Presence Loss Detection
- **File**: `automations_office_heating_away.yaml`
- **Trigger**: No presence for > 15 minutes
- **Actions**:
  - Reduce target temperature to away_temperature
  - Keep underfloor heating minimal
  - Disable YETI heater
  - Log away mode activation

#### H. Override Management
- **File**: `automations_office_heating_override.yaml`
- **Trigger**: Manual override initiated via input_boolean
- **Duration**: Respects `office_manual_override_duration` setting
- **Actions**:
  - Suspend automated heating decisions
  - Allow manual control
  - Auto-disable after timeout

#### I. Weather Forecast Integration
- **File**: `automations_office_heating_forecast.yaml`
- **Integration**: Meteorologisk institutt (Met.no)
- **Trigger**: Hourly forecast update
- **Actions**:
  - Fetch 48-hour forecast
  - Calculate temperature trends
  - Adjust heating intensity based on forecast
  - Modify preheat duration if cold front expected
  - Log forecast-based decisions

#### J. Smart Notifications & Human Intervention
- **File**: `automations_office_heating_notifications.yaml`
- **File**: `automations_office_heating_interventions.yaml`
- **Trigger**: Various system conditions (see section 3.6)
- **Actions**:
  - Send phone notifications for actionable items
  - Log all events to event history
  - Provide action confirmation buttons
  - Track user responses

#### K. Event Logging & History
- **File**: `automations_office_heating_logging.yaml`
- **Integration**: History Stats + Custom MQTT logger
- **Trigger**: Every significant system event
- **Actions**:
  - Log event with timestamp, type, and details
  - Store in home assistant history
  - Publish to MQTT for dashboard display
  - Maintain rolling 7-day event log
  - Provide event analytics

### 4.2 Supporting Helper Entities

Create in `input_booleans/office_hvac_booleans.yaml`:
```yaml
office_heating_enabled:
  name: Office Heating Enabled
  initial: true

office_door_closed:
  name: Office Door State (helper)

office_presence_detected:
  name: Office Presence Detected (helper)

office_in_preheat:
  name: Office in Preheat Mode

office_away_mode:
  name: Office Away Mode
```

Create in `input_numbers/office_hvac_inputs.yaml`:
```yaml
office_preheat_start_hour:
  name: Office Preheat Start (DOW)
  min: 0
  max: 23
  step: 1
  initial: 8  # 8:00 AM

office_preheat_duration_min:
  name: Preheat Duration (minutes)
  min: 15
  max: 120
  step: 5
  initial: 30
```

---

## 5. Dashboard Requirements

### 5.1 New Office Room Dashboard View

**Location**: Valiug Home UI > Office Room Tab

**Sections**:

#### Section 1: Temperature Status
- Current room temperature (PresenceSensorOffice01)
- Target temperature (input_number.office_target_temperature)
- Outdoor temperature (GW2000A)
- Temperature trend graph (mini-graph-card)
- Comfort indicator (comfort badge based on target vs current)

#### Section 2: Climate Control
- Moes Thermostat status (mode, heat demand)
- Underfloor heating valve state
- YETI heater state (if available)
- Manual temperature override button
- Quick preset buttons: 18°C, 20°C, 21°C, 22°C

#### Section 3: Occupancy & Conditions
- Presence status (PresenceSensorOffice01)
- Door state (DoorSensorOffice01)
- Window shutter position
- Room illuminance
- Last presence detection time

#### Section 4: Heating Status
- Heating mode (Auto/Heat/Off)
- Heating intensity % (PID output)
- Current automation state (Idle/Heating/Preheating/Away)
- Next scheduled preheating event
- Weather compensation adjustment

#### Section 5: Work Schedule
- "Working From Home Tomorrow" button (creates calendar entry)
- Next calendar event in office
- Preheating status for upcoming events
- Recent WFH check-ins (last 7 days)

#### Section 6: Event Log
- **Live Event Feed** (last 50 events, scrollable)
- **Timestamp**: When event occurred
- **Event Type Icon**: 🔥 Heating, ❄️ Cooling, 📅 Calendar, ⚠️ Alert, ✅ Success
- **Event Message**: "Heating activated", "Away mode on", "Door open alert sent"
- **Event Details**: Temperature, trigger condition, action taken
- **Auto-scroll**: Shows newest events at top
- **Filters**: Show all / Errors only / Notifications sent
- **Export**: Download event log (CSV)
- **Time Range**: Today / This week / Last 30 days

**Sample Event Log Display**:
```
🔥 14:23:45 | Heating Activated | Room: 18.2°C | Target: 21°C | Mode: Door-Closed
⚠️ 14:24:12 | Manual Notification | Close office door for efficient heating | Sent to phone
✅ 14:25:00 | User Confirmed | Door closed action confirmed
🌡️ 14:28:33 | Temperature Update | Room: 19.5°C | Heating active | Intensity: 75%
☀️ 14:30:15 | Forecast Check | Warming trend detected | Reducing intensity to 60%
❄️ 14:45:22 | Heating Stopped | Target reached | Current: 21.1°C | Mode: Idle
📅 15:00:00 | Calendar Event | Next event detected | 16:00 Meeting | Monitoring mode
🔄 15:02:30 | Weather Update | Forecast updated | Next 6h: -1°C trend | Preheat prepared
⚠️ 15:10:15 | Manual Intervention Suggested | Open door for fast heating? | Awaiting response
```

#### Section 7: Weather Forecast
- **Current Conditions** (from GW2000A):
  - Temperature, humidity, wind speed
  - Pressure, UV index
- **Met.no Integration Status**: Last updated (timestamp)
- **Hourly Forecast** (next 24 hours, scrollable chart):
  - Temperature trend line
  - Precipitation probability bars
  - Wind indicators
- **Heating Impact Analysis**:
  - Expected temperature change in 2 hours
  - Recommended heating adjustment
  - Passive heating opportunity indicator
- **7-Day Trend**:
  - Mini forecast cards
  - Average high/low per day
  - Precipitation summary

#### Section 8: System Settings (Collapsible)
- Heating enabled toggle
- Presence required toggle
- Calendar preheating toggle
- Weather compensation toggle
- Manual override controls with timer
- PID tuning controls (Kp, Ki, Kd)
- Notification preferences:
  - Enable/disable close-door alerts
  - Enable/disable open-door suggestions
  - Enable/disable passive heating tips
  - Enable/disable critical alerts only

---

## 6. MQTT Topics & Messages

### Temperature Controller Topics
```
office/climate/current_temp          → Room temperature
office/climate/target_temp           → Target temperature
office/climate/heating_active        → true/false
office/climate/mode                  → "auto" / "heat" / "off" / "preheat"
office/climate/intensity             → 0-100 (heating intensity)
```

### Presence & Environment
```
office/presence/detected             → true/false
office/presence/duration_sec         → seconds since detection
office/door/open                     → true/false
office/outdoor/temperature           → Outdoor temperature
```

### Preheating & Calendar
```
office/calendar/next_event           → Event name
office/calendar/event_start          → ISO timestamp
office/preheat/active                → true/false
office/preheat/start_time            → ISO timestamp
```

### Event Logging Topics
```
office/events/latest                 → Full JSON event object
office/events/count_today            → Number of events today
office/events/last_notification      → Last notification sent
office/events/log_json               → Full event history (JSON array)
office/events/[event_type]           → Counter for specific event types:
  - heating_started
  - heating_stopped
  - door_opened
  - door_closed
  - notification_sent
  - user_confirmed
```

### Weather Forecast Topics (Met.no Integration)
```
office/weather/forecast/temp_now     → Current temperature
office/weather/forecast/temp_1h      → Forecast 1 hour ahead
office/weather/forecast/temp_2h      → Forecast 2 hours ahead
office/weather/forecast/temp_6h      → Forecast 6 hours ahead
office/weather/forecast/trend_2h     → "warming" / "cooling" / "stable"
office/weather/forecast/trend_6h     → "warming" / "cooling" / "stable"
office/weather/forecast/precipitation_1h  → Probability %
office/weather/forecast/wind_speed   → m/s
office/weather/forecast/last_update  → ISO timestamp
office/weather/forecast/status       → "fresh" / "stale" / "error"
```

### Notification Topics
```
office/notifications/pending         → Count of pending notifications
office/notifications/last_sent       → Details of last notification
office/notifications/last_action     → User action taken ("confirmed"/"dismissed"/"timeout")
office/notifications/response_time   → Seconds until user responded
```

---

## 7. Event Logging System

### Event Logger Architecture

**Core Component**: Custom MQTT-based event logger

**Event Categories**:
1. **Heating Events**: Started, stopped, mode changes
2. **Presence Events**: Detected, lost, duration milestones
3. **Door Events**: Opened, closed, prolonged open
4. **Temperature Events**: Updates, threshold crossings
5. **Forecast Events**: Updates, significant changes
6. **Calendar Events**: Meeting detected, preheating
7. **Notification Events**: Sent, confirmed, dismissed
8. **System Events**: Errors, offline sensors, restarts
9. **User Actions**: Manual overrides, settings changes

### Event Data Structure

Each event stored with:
```json
{
  "timestamp": "2025-10-28T14:23:45.123Z",
  "event_id": "unique-uuid",
  "type": "heating_started",
  "category": "heating",
  "severity": "info",
  "title": "Heating Activated",
  "description": "Presence detected in office, door closed",
  "icon": "🔥",
  "details": {
    "room_temp": 18.2,
    "target_temp": 21.0,
    "mode": "door_closed",
    "door_open": false,
    "presence": true
  },
  "action_taken": "activate_thermostat",
  "notification_sent": true,
  "user_responded": false,
  "response_time_sec": null
}
```

### Event Log Storage

**Retention Policy**:
- Last 50 events: In-memory for dashboard display
- Last 7 days: Stored in history statistics
- Last 30 days: Archived in InfluxDB (optional)

**Dashboard Access**:
- Real-time display in event log section
- Filter by date range
- Filter by event type
- Search by keyword
- Export to CSV

---

## 8. Notification Management

### Notification Service Configuration

**Phone Notification Device**: Nokia XR21 (from automations.yaml)
- Service: `notify.mobile_app_nokia_xr21`
- Supports: Title, message, action buttons

### Notification Delivery Rules

**Action-Required Notifications** (Phone + Dialog):
- Close door alerts (when room losing heat)
- Open door suggestions (for fast heating)
- System errors/failures
- Sensor offline alerts

**Informational Notifications** (Phone Only):
- Heating started/stopped (optional, controlled by toggle)
- Calendar preheating activated
- Away mode engaged
- Weather significant changes

**Event Log Only** (No Phone Notification):
- Temperature updates (continuous)
- Minor status changes
- Non-actionable information

### User Response Tracking

**Action Buttons on Notifications**:
```
Notification: "Close office door?"
Buttons: [Door Closed] [Remind Later] [Ignore]

Notification: "Open door for fast heating?"
Buttons: [Door Opened] [No Thanks] [Already Done]
```

**Response Tracking**:
- Log user response (confirmed/dismissed/timeout)
- Time until response
- Track notification effectiveness
- Adjust notification frequency based on patterns

---

## 9. Met.no Weather Forecast Integration

### Integration Setup

**Home Assistant Integration**: Meteorologisk institutt
- **Entity Prefix**: `weather.met_` (or configured prefix)
- **Update Frequency**: Hourly
- **Coordinate**: Configured for office location
- **Forecast Entities**:
  - `weather.met_office`: Current conditions + forecast

### Forecast Data Extraction

**Hourly Forecast Access**:
```yaml
{{ state_attr('weather.met_office', 'forecast')[0] }}
# Returns: {datetime, temperature, humidity, pressure, wind_bearing, wind_speed, condition, ...}
```

**Temperature Trend Analysis**:
```
Function: analyze_forecast_trend()
- Get current forecast[0].temperature (now)
- Get forecast[2].temperature (2 hours)
- Get forecast[6].temperature (6 hours)
- Calculate slope and direction
- Return: "warming" / "cooling" / "stable"
```

### Forecast-Based Heating Adjustments

**Table: Forecast Response Strategy**

| Scenario | Current Outdoor | Forecast (2h) | Action | Adjustment |
|----------|-----------------|---------------|--------|------------|
| Cold, warming | 5°C | 8°C | Reduce heating | -20% intensity |
| Cold, stable | 5°C | 5°C | Maintain | 0% change |
| Cold, cooling | 5°C | 2°C | Increase heating | +20% intensity |
| Warm, stable | 15°C | 15°C | Consider passive | Close heating, monitor |
| Warm, cooling | 15°C | 10°C | Prepare heating | Warm up gradually |
| Warming trend 6h | Varies | Trend up | Prepare lower target | -0.5°C |

---

## 10. Implementation Sequence

### Phase 1: Core Heating Logic (Week 1)
1. ✓ Document automation plan (this file)
2. Create main presence detection automation
3. Create temperature monitoring automation
4. Create door state handling automation
5. Create event logging foundation
6. Test basic heating scenarios
7. Validate MQTT topic messaging

### Phase 2: Advanced Features (Week 2)
1. Implement calendar integration
2. Create calendar preheating automation
3. Build work-from-home check-in script
4. Implement absence/away mode
5. Setup Met.no forecast integration
6. Create forecast-based heating adjustments
7. Test calendar and forecast features

### Phase 3: Notifications & Logging (Week 3)
1. Configure phone notifications
2. Create notification automations (door alerts, etc.)
3. Implement event logging system
4. Create event log MQTT publishing
5. Setup notification response tracking
6. Test notification delivery and responses

### Phase 4: Dashboard & UI (Week 4)
1. Design office room dashboard view
2. Create dashboard cards and sections
3. Create event log card with filters
4. Add weather forecast section
5. Add calendar event creation button
6. Add temperature preset buttons
7. Style and optimize UI

### Phase 5: Testing & Tuning (Week 5)
1. Full system integration testing
2. Weather forecast and compensation testing
3. Override mechanism testing
4. Calendar preheating validation
5. Notification delivery and response testing
6. Event log accuracy verification
7. Performance optimization
8. User acceptance testing

---

## 11. Configuration Variables Reference

```yaml
# Temperature Control
office_target_temperature: 21.0        # Default target °C
office_away_temperature: 18.0          # Away mode target
office_comfort_tolerance: 0.5          # ±0.5°C from target
office_overheat_threshold: 2.0         # Alert if exceeds target by this much

# Timing
presence_minimum_duration: 300         # 5 minutes in seconds
presence_timeout: 900                  # 15 minutes without detection
preheat_duration: 1800                 # 30 minutes in seconds
calendar_check_time: "22:00"           # Daily calendar check

# Door Logic
door_open_heating_multiplier: 1.5      # 50% more aggressive heating when open
door_open_max_duration: 900            # 15 minutes max with door open
door_open_alert_threshold: 600         # Send alert after 10 min open

# YETI Heater
yeti_enabled_when_door_open: true
yeti_target_temp_adjustment: +1        # Add 1°C to target when door open
yeti_fast_heating_available: true

# PID Control
pid_kp: 1.0                            # Proportional gain
pid_ki: 0.1                            # Integral gain
pid_kd: 0.05                           # Derivative gain

# Weather Compensation
weather_comp_enabled: true
weather_comp_max_offset: 2.0           # Max ±2°C adjustment
outdoor_threshold: 18                  # Below this = heating benefit

# Weather Forecast (Met.no)
forecast_enabled: true
forecast_lookahead_hours: 6            # Check forecast 6 hours ahead
forecast_warming_reduction: 0.20       # Reduce by 20% if warming trend
forecast_cooling_increase: 0.20        # Increase by 20% if cooling trend
forecast_preheat_adjust: 15            # Add 15 min if cold front expected

# Notifications
notification_service: notify.mobile_app_nokia_xr21
notification_close_door_enabled: true
notification_open_door_enabled: true
notification_passive_heating_enabled: true
notification_critical_alerts_only: false
notification_quiet_hours: "21:00-08:00"  # Suppress non-critical alerts

# Event Logging
event_log_max_entries: 50              # Keep last 50 events in memory
event_log_retention_days: 7            # Keep events for 7 days
event_log_archive_influxdb: false      # Optional InfluxDB archival
event_log_export_csv_enabled: true

# User Response Tracking
notification_response_timeout: 3600    # 60 min until notification expires
track_notification_effectiveness: true # Log response patterns
adjust_frequency_based_patterns: true  # Learn from user responses

# Calendar Integration
calendar_keywords: ["office", "work", "meeting", "call", "wfh"]
calendar_preheat_minutes: 30           # Start heating 30 min before
calendar_check_frequency: 3600         # Check every hour
```

---

## 12. Entity Mapping

### Zigbee2MQTT Devices → Home Assistant

| Device | Entity ID Pattern | Notes |
|--------|------------------|-------|
| MoesThermostatOffice01 | `climate.moes_thermostat_office01` | Controls heating |
| PresenceSensorOffice01 | `binary_sensor.presence_sensor_office01_presence` | Motion detection |
| PresenceSensorOffice01 | `sensor.presence_sensor_office01_temperature` | Room temp |
| PresenceSensorOffice01 | `sensor.presence_sensor_office01_illuminance` | Light level |
| DoorSensorOffice01 | `binary_sensor.door_sensor_office01` | Door open/closed |
| GW2000A | `sensor.gw2000a_temperature` | Outdoor temp |
| Office Shutter | `cover.office_shutter` | Window covering |
| YETI Heater | `climate.yeti_hallway` (approx) | Hallway heater |

---

## 13. Success Criteria

### Functional Requirements
- [ ] Room reaches 21°C within 15 minutes of presence detection
- [ ] Heating stops when target temperature is reached
- [ ] Door-open scenario uses YETI heater appropriately
- [ ] Calendar preheating starts 30 min before events
- [ ] Away mode activates within 15 min of presence loss
- [ ] Weather compensation adjusts target by -2 to +2°C
- [ ] Met.no forecast data is fetched and analyzed hourly
- [ ] Forecast adjustments reduce/increase heating by expected amounts
- [ ] All significant events are logged with timestamps
- [ ] Phone notifications are delivered for action-required scenarios
- [ ] User can confirm notification actions via buttons
- [ ] Event log shows last 50 events with proper filtering

### User Experience Requirements
- [ ] Dashboard displays real-time temperature
- [ ] Event log shows recent system activities with icons
- [ ] Weather forecast is visible with trends and adjustments
- [ ] WFH check-in button works without UI navigation
- [ ] Calendar integration is transparent (no manual config)
- [ ] Override functionality is intuitive and time-limited
- [ ] All automations can be toggled on/off
- [ ] Notification preferences can be configured
- [ ] Users receive phone notifications for significant events
- [ ] Dashboard event log is clear and informative
- [ ] Users understand why heating actions occur (via notifications)

### System Requirements
- [ ] No automation conflicts
- [ ] MQTT messaging is stable and reliable
- [ ] Automations respond within 10 seconds of trigger
- [ ] System handles sensor failures gracefully
- [ ] Event logging doesn't impact performance
- [ ] Forecast data caching prevents excessive API calls
- [ ] Notification queue prevents notification spam
- [ ] All MQTT topics are properly published and consumed
- [ ] Event log is properly persisted and retrievable

### Notification Requirements
- [ ] Close-door alerts only when room losing heat
- [ ] Open-door suggestions only when beneficial
- [ ] Critical alerts are delivered immediately
- [ ] Quiet hours respected for non-critical notifications
- [ ] User responses are tracked and logged
- [ ] Notification effectiveness improves over time

---

## 14. Troubleshooting Guide

### Issue: Room not heating despite presence
**Check**:
1. Heating enabled toggle is ON
2. Thermostat device is responding (check zigbee2mqtt status)
3. Door sensor is working (check door state in dashboard)
4. Target temperature is set correctly

### Issue: YETI heater not activating
**Check**:
1. Door sensor reports open
2. YETI device is paired and responding
3. Heating mode is active
4. Check YETI device status in Home Assistant

### Issue: Calendar preheating not triggering
**Check**:
1. Calendar integration is configured
2. Event contains "office" or "work" keyword
3. Time is set correctly (check system clock)
4. Calendar preheating toggle is enabled

### Issue: Overheating (room temperature exceeds target)
**Check**:
1. Increase PID Kd (derivative) to reduce overshoot
2. Decrease target temperature
3. Check for external heat sources (sun, other devices)

### Issue: Notifications not being delivered
**Check**:
1. Phone notification service is configured correctly
2. Notification device is available in Home Assistant
3. Check notification service logs for errors
4. Verify notification preferences are enabled

### Issue: Event log not showing events
**Check**:
1. MQTT topics are being published to
2. Event logging automation is enabled
3. Check Home Assistant history for events
4. Verify MQTT broker connectivity

### Issue: Forecast data not updating
**Check**:
1. Met.no integration is installed and enabled
2. Weather entity is available (`weather.met_*`)
3. Check integration logs for errors
4. Verify internet connectivity
5. Check forecast data freshness (should be < 1 hour old)

---

## 15. Future Enhancements

- **Multi-zone heating**: Extend to other rooms
- **AI learning**: Automatically adjust PID values based on performance
- **Predictive heating**: Use weather forecast for proactive preheating
- **Occupancy patterns**: Learn typical presence patterns
- **Cost optimization**: Track heating costs and optimize
- **Integration with other rooms**: Avoid simultaneous heating of multiple zones
- **Guest mode**: Temporary preheating for visitors

---

## 16. Notes & Observations

- System leverages existing input booleans and numbers
- All devices are on Zigbee2MQTT (consistent network)
- MQTT broker is available for state publishing
- Home Assistant calendar integration is ready
- Existing sensor infrastructure supports full automation
- Dashboard cards (mini-graph, mushroom, etc.) are already available

---

**Next Steps**:
1. Review and validate this plan with user requirements
2. Begin Phase 1 implementation (core heating logic)
3. Test each automation individually before integration
4. Create supporting dashboard view
5. Perform full system integration testing
