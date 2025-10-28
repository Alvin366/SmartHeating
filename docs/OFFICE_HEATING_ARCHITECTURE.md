# Office Heating Automation System Architecture

**Visual Reference for System Design**

---

## System Data Flow Diagram

```
┌─────────────────────────────────────────────────────────────┐
│                      INPUT LAYER                             │
├─────────────────────────────────────────────────────────────┤
│                                                               │
│  SENSORS (Zigbee2MQTT)                                       │
│  ┌──────────────────────────┐                                │
│  │PresenceSensorOffice01    │ → Motion, Temp, Illuminance  │
│  └──────────────────────────┘                                │
│  ┌──────────────────────────┐                                │
│  │DoorSensorOffice01        │ → Door Open/Closed           │
│  └──────────────────────────┘                                │
│  ┌──────────────────────────┐                                │
│  │MoesThermostatOffice01    │ → Feedback: Room Temp        │
│  └──────────────────────────┘                                │
│                                                               │
│  ENVIRONMENTAL DATA                                          │
│  ┌──────────────────────────┐                                │
│  │GW2000A Weather Station   │ → Outdoor Temp/Humidity      │
│  └──────────────────────────┘                                │
│  ┌──────────────────────────┐                                │
│  │Met.no (Weather Forecast) │ → 7-day forecast, Hourly     │
│  └──────────────────────────┘                                │
│  ┌──────────────────────────┐                                │
│  │Google Calendar           │ → Office Events              │
│  └──────────────────────────┘                                │
│  ┌──────────────────────────┐                                │
│  │Office Shutter Position   │ → Window Coverage Level      │
│  └──────────────────────────┘                                │
│                                                               │
└─────────────────────────────────────────────────────────────┘
                            ↓
                    (All sensors → MQTT)
                            ↓
┌─────────────────────────────────────────────────────────────┐
│                   PROCESSING LAYER                           │
├─────────────────────────────────────────────────────────────┤
│                                                               │
│  HOME ASSISTANT AUTOMATIONS (11 core automations)            │
│  ┌────────────────────────────────────────────────────────┐  │
│  │ Detection & Logic                                      │  │
│  │ ├─ Presence Detection (>5 min = activation)           │  │
│  │ ├─ Door State Analysis (sealed vs open)               │  │
│  │ ├─ Temperature Monitoring (continuous)                │  │
│  │ ├─ Calendar Event Detection (daily check 22:00)       │  │
│  │ ├─ Weather Forecast Analysis (hourly)                 │  │
│  │ ├─ Absence Detection (>15 min = away mode)            │  │
│  │ ├─ Override Management (manual control, timeout)      │  │
│  │ └─ Event Logging (all significant events)             │  │
│  └────────────────────────────────────────────────────────┘  │
│                                                               │
│  DECISION ENGINES                                            │
│  ┌────────────────────────────────────────────────────────┐  │
│  │ Heating Control Logic                                  │  │
│  │ IF presence > 5 min AND room_temp < 21 AND            │  │
│  │    outdoor_temp < room_temp:                          │  │
│  │    IF door_closed:                                    │  │
│  │        activate_underfloor_heating()                  │  │
│  │    ELSE:                                              │  │
│  │        activate_yeti_heater()                         │  │
│  │        activate_underfloor_heating(lower_priority)    │  │
│  └────────────────────────────────────────────────────────┘  │
│  ┌────────────────────────────────────────────────────────┐  │
│  │ Forecast-Based Adjustments                             │  │
│  │ IF forecast_warming_trend:                             │  │
│  │    reduce_heating_intensity(20%)                      │  │
│  │ ELSE IF forecast_cooling_trend:                        │  │
│  │    increase_heating_intensity(20%)                    │  │
│  └────────────────────────────────────────────────────────┘  │
│  ┌────────────────────────────────────────────────────────┐  │
│  │ Notification Logic                                     │  │
│  │ IF door_open_duration > 10min AND room_losing_heat:   │  │
│  │    send_notification("Close door")                    │  │
│  │ IF room_cold AND door_closed AND yeti_available:      │  │
│  │    send_notification("Open door for fast heating")    │  │
│  └────────────────────────────────────────────────────────┘  │
│  ┌────────────────────────────────────────────────────────┐  │
│  │ Event Logging                                          │  │
│  │ FOR each significant event:                            │  │
│  │    log_event(timestamp, type, details, icon)          │  │
│  │    publish_to_mqtt(office/events/latest)              │  │
│  │    store_in_history_stats()                           │  │
│  └────────────────────────────────────────────────────────┘  │
│                                                               │
│  HELPER ENTITIES (Input Controls)                            │
│  ├─ input_boolean.office_*_enabled (toggles)                │
│  ├─ input_number.office_*_temperature (targets)             │
│  ├─ input_number.office_pid_* (tuning)                      │
│  └─ input_boolean.office_notify_* (preferences)             │
│                                                               │
└─────────────────────────────────────────────────────────────┘
                            ↓
            (MQTT publish for all state changes)
                            ↓
┌─────────────────────────────────────────────────────────────┐
│                    OUTPUT LAYER                              │
├─────────────────────────────────────────────────────────────┤
│                                                               │
│  MQTT MESSAGE BROKER (Mosquitto)                             │
│  ├─ office/climate/* (thermostat state)                      │
│  ├─ office/events/* (event log topics)                       │
│  ├─ office/weather/* (forecast data)                         │
│  ├─ office/notifications/* (notification status)             │
│  └─ office/presence/* (occupancy data)                       │
│                                                               │
│  CONTROL DEVICES (Zigbee2MQTT)                               │
│  ┌──────────────────────────────────────────────────────┐   │
│  │ MoesThermostatOffice01                               │   │
│  │ ├─ Command: Set target temperature                   │   │
│  │ ├─ Command: Set mode (Heat/Cool/Auto/Off)            │   │
│  │ ├─ Command: Open underfloor heating valve            │   │
│  │ └─ Response: Current mode, valve state, temp feedback│   │
│  └──────────────────────────────────────────────────────┘   │
│  ┌──────────────────────────────────────────────────────┐   │
│  │ YETI Hallway Heater                                  │   │
│  │ ├─ Command: Turn on/off                              │   │
│  │ ├─ Command: Set mode                                 │   │
│  │ └─ Response: Current state, temperature              │   │
│  └──────────────────────────────────────────────────────┘   │
│                                                               │
│  NOTIFICATIONS                                               │
│  ├─ Phone: notify.mobile_app_nokia_xr21                      │
│  ├─ Title: Event type + actionable message                   │
│  ├─ Data: Action buttons (Close Door, Open Door, etc.)       │
│  └─ Response: Track user actions and response time           │
│                                                               │
│  DASHBOARD/UI                                                │
│  ├─ Home Assistant Lovelace (office_room view)               │
│  ├─ Temperature Status (real-time)                           │
│  ├─ Climate Control Cards                                    │
│  ├─ Event Log (filterable, searchable)                       │
│  ├─ Weather Forecast (24h + 7-day)                           │
│  ├─ Work Schedule & WFH Check-in                             │
│  └─ System Settings (toggles, preferences)                   │
│                                                               │
└─────────────────────────────────────────────────────────────┘
```

---

## Automation Trigger & Response Matrix

```
TRIGGER                    CONDITIONS              PRIMARY ACTION        SECONDARY ACTION
─────────────────────────────────────────────────────────────────────────────────────────
Presence detected          Duration > 5 min        Activate heating      Log event
(>5 minutes)              Room < 21°C              Set mode based        Publish MQTT
                          Outdoor < Indoor         on door state

Door opens                 Heating active          Switch to YETI        Update heating
(state change)             Room < 20°C             + underfloor          strategy
                                                                         Log door event

Door open long             Duration > 10 min       Send close-door       Schedule retry
(monitoring)               Room temp dropping      notification          notification

Temperature reaches        Current ≈ Target        Deactivate heating    Log completion
target (±0.5°C)           No presence             Set mode to idle      Publish MQTT

No presence detected       Duration > 15 min       Switch to away mode   Reduce target
(timeout)                                         (18°C target)         to 18°C

Calendar event             Event contains          Enable preheating     Start timer
detected                   office/work/meeting     Set 30-min timer      Log event
(22:00 daily)             keywords

Preheating timer           Time remaining = 0      Start heating         Log preheating
expires                    No active heating       Set target to 21°C    activation

Forecast updates           Hour change             Analyze trends        Adjust heating
(hourly)                   Met.no data ready       (warming/cooling)     intensity

Warming trend              Next 2h temp > now      Reduce heating        Log forecast
detected                   Temperature rising      intensity (20%)       decision

Cooling trend              Next 2h temp < now      Increase heating      Log forecast
detected                   Temperature falling     intensity (20%)       decision

Manual override            Input_boolean ON        Suspend auto logic    Log override
initiated                  Timer started           Allow manual control  Start countdown

Override timeout           Duration reached        Resume auto logic     Log override
expires                                           Cancel suspension     expiration

User notification          Action button           Log response          Update metrics
response                   pressed                 Adjust frequency      Track learning

System event               Major heating           Log event             Publish MQTT
(heating on/off)          change                  Update state          Send if critical
                           Decision made           Publish metrics       Notify if alert

Manual setting             Input changed           Update behavior       Recalculate
change                     (target temp, etc)      Log change            automations

Sensor offline             Sensor unavailable      Send critical alert   Log error
                          Duration > 10 min       Disable relevant      Suggest fix
                                                 automations
```

---

## State Machine Diagram

```
                          ┌─────────────┐
                          │   STARTUP   │
                          └──────┬──────┘
                                 │
                    ┌────────────┴────────────┐
                    ▼                         ▼
         ┌──────────────────┐     ┌──────────────────┐
         │  HEATING READY   │     │   DISABLED MODE  │
         │  (monitoring)    │     │  (all systems off)
         └──────────────────┘     └──────────────────┘
                    ▲                         ▲
                    │                         │
         ┌──────────┴──────────┐   ┌──────────┴────────────┐
         │ Presence > 5 min?   │   │ User disables via UI? │
         │ Room < 21°C?        │   │                        │
         │ Outdoor < Indoor?   │   │                        │
         │                     │   │                        │
         └─────────┬───────────┘   └──────────────────────┘
                   │
                   ▼
    ┌──────────────────────────────────┐
    │     HEATING_MODE_SELECTION       │
    │ (decide heating strategy)        │
    └──────────┬───────────────────────┘
               │
    ┌──────────┴──────────┐
    │   Door state?       │
    │                     │
    ▼                     ▼
┌──────────────┐  ┌──────────────────┐
│ DOOR_CLOSED  │  │  DOOR_OPEN      │
│              │  │                  │
│ Strategy:    │  │ Strategy:        │
│ ▪ Use        │  │ ▪ Use YETI       │
│   underfloor │  │   heater         │
│   heating    │  │ ▪ Use underfloor │
│ ▪ Efficient  │  │   (lower)        │
│ ▪ Slow       │  │ ▪ Fast response  │
│              │  │ ▪ Higher target  │
└──────┬───────┘  └────────┬─────────┘
       │                   │
       └────────┬──────────┘
                ▼
    ┌──────────────────────────┐
    │  HEATING_ACTIVE          │
    │                          │
    │ Monitor:                 │
    │ ▪ Room temperature       │
    │ ▪ Door state changes     │
    │ ▪ Presence status        │
    │ ▪ Forecast updates       │
    │                          │
    │ Actions:                 │
    │ ▪ Adjust heating         │
    │ ▪ Log updates            │
    │ ▪ Send alerts if needed  │
    │                          │
    └────────┬────────────────┘
             │
    ┌────────┴─────────────────┐
    │   Exit conditions:        │
    │                           │
    ├─ Room reached target      │
    ├─ No presence >15 min      │
    ├─ User override expires    │
    └─ Manual disable           │
             │
             ▼
    ┌──────────────────────┐
    │  HEATING_OFF         │
    │                      │
    │ ▪ Stop heating       │
    │ ▪ Set idle mode      │
    │ ▪ Monitor for next   │
    │   trigger            │
    │                      │
    └──────────┬───────────┘
               │
               └─────────────────────────┐
                                         │
                    ┌────────────────────┴─┐
                    ▼                      ▼
            ┌──────────────┐     ┌──────────────────┐
            │ Presence     │     │ Away Mode        │
            │ detected?    │     │ (>15 min away)   │
            │              │     │                  │
            │ YES → back   │     │ Target: 18°C     │
            │ to HEATING   │     │ Passive heating  │
            │              │     │ Only             │
            │ NO → stay    │     │                  │
            │ in monitoring│     │ Return to        │
            │              │     │ HEATING_READY    │
            └──────────────┘     │ when presence    │
                                 │ detected         │
                                 └──────────────────┘
```

---

## Decision Tree for Heating Activation

```
                    START: Is Presence Detected?
                           │
                     ┌─────┴─────┐
                    NO          YES
                     │           │
                    EXIT      Duration > 5 min?
                     │           │
                           ┌─────┴─────┐
                          NO          YES
                           │           │
                          EXIT     Is Room Temp < 21°C?
                                     │
                                  ┌──┴──┐
                                 NO    YES
                                 │      │
                                EXIT   Is Outdoor Temp < Room Temp?
                                       │
                                    ┌──┴──┐
                                   NO    YES
                                   │      │
                                  EXIT   Is Manual Override Active?
                                         │
                                      ┌──┴──┐
                                     NO    YES
                                     │      │
                                     │     Use Manual Settings
                                     │      │
                                     │    Proceed to Heating
                                     │      │
                                     └──┬───┘
                                        ▼
                            Check Heating Enabled Flag
                                        │
                                    ┌───┴───┐
                                   NO      YES
                                   │        │
                                  EXIT   Is Presence Required?
                                         │
                                    ┌────┴────┐
                                   NO        YES
                                   │          │
                               PROCEED    Use Away Temp (18°C)
                                   │          │
                                   └────┬─────┘
                                        ▼
                               Check Door State
                                        │
                              ┌─────────┴──────────┐
                            CLOSED              OPEN
                              │                  │
                    ┌──────────▼──────────┐   ┌──┴────────────────┐
                    │ Activate:           │   │ Activate:         │
                    │ • Underfloor        │   │ • YETI heater     │
                    │ • AC heating        │   │ • Underfloor      │
                    │ • Target: 21°C      │   │ • Target: 22°C    │
                    │ • Efficient mode    │   │ • Fast mode       │
                    └──────────┬──────────┘   │ • Monitor door    │
                               │              └───┬────────────────┘
                               │                  │
                               └──────────┬───────┘
                                          ▼
                            HEATING ACTIVE: Monitor & Adjust
                                          │
                                ┌─────────┴──────────┐
                           MONITORING           DECISION LOOP
                           CONTINUES            │
                              │             Check Forecast
                              │             Check Temperature
                              │             Check Door State
                              │             Check Presence
                              │                 │
                              │             Exit Condition Met?
                              │                 │
                              └─────┬───────────┘
                                    │
                                    ▼
                                STOP HEATING
                                    │
                                RETURN TO
                                MONITORING
```

---

## Component Interaction Timeline (Example Scenario)

```
TIME    COMPONENT              EVENT                      ACTION
─────────────────────────────────────────────────────────────────────
08:00   Calendar Integration   Check for office events    Find 09:00 meeting
        Event Logger          Log: Calendar check        Store event

08:29   Preheating Timer      Timer triggered            Start preheating
        Heating System        Activate heating           Target 21°C
        Event Logger          Log: Preheating started    Record start time

08:35   Temperature Sensor    Room 16°C                  Continue heating
        Forecast System       Check forecast             Cooling trend (-1°C/h)
        Heating System        Increase intensity 20%     From 70% → 85%

08:42   Presence Sensor       Motion detected            Confirm occupancy
        Event Logger          Log: Presence detected     Record timestamp

08:45   Door Sensor           Door opened                Switch strategy
        Heating System        Activate YETI heater      Fast heating
        Temperature Sensor    Room 18°C, heating active  Continue monitoring

08:47   YETI Heater          Reaches target temp         Room warming
        Notification System   Send door alert            User sees notification
        Event Logger          Log: Door alert sent       Record notification

08:48   User Response         User closes door           Press "Door Closed"
        Notification System   Log user action            Record response
        Heating System        Switch back to underfloor  Resume efficient mode
        Event Logger          Log: User confirmed        Record action

09:00   Calendar Integration  Meeting starts             Resume presence-based
        Heating System        Room at target (21.1°C)    Reduce intensity to 50%

09:15   Presence Sensor       Still detected             Continue monitoring
        Temperature Sensor    Room stable at 21°C        Minimal adjustments

10:30   Presence Sensor       No motion 15+ min          Trigger away check
        Heating System        Check time (during work)   Stay in heating ready
        Event Logger          Log: Away timeout reached  Record state

11:30   User Input            Override + 60 min timer    Manual control mode
        Heating System        Use manual settings        Temperature 22°C
        Event Logger          Log: Override activated    Record timeout

12:30   Timer Expired         Override timeout           Return to auto mode
        Heating System        Resume auto logic          Back to 21°C target
        Event Logger          Log: Override expired      Record end time
```

---

## MQTT Message Flow Example

```
Office Heating Automation Message Flow
========================================

TRIGGER: Presence detected > 5 minutes, room < 21°C, outdoor < room

HOME ASSISTANT AUTOMATION:
  presence_detected: binary_sensor.presence_sensor_office01_presence = ON
  presence_duration: {{ (now() - as_datetime(states.binary_sensor.presence_sensor_office01_presence.last_changed)).total_seconds() }} > 300

DECISION LOGIC:
  room_temp = states('sensor.presence_sensor_office01_temperature') = 18.2
  target_temp = states('input_number.office_target_temperature') = 21.0
  outdoor_temp = states('sensor.gw2000a_temperature') = 8.5

  IF room_temp < target_temp AND outdoor_temp < room_temp:
    door_state = states('binary_sensor.door_sensor_office01') = 'off' (closed)
    heating_mode = 'door_closed'
    action = 'activate_heating'

MQTT PUBLISH SEQUENCE:
  ┌─────────────────────────────────────────┐
  │ Topic: office/climate/mode              │
  │ Payload: "door_closed"                  │
  │ Retain: true                            │
  └─────────────────────────────────────────┘
                    ↓
  ┌─────────────────────────────────────────┐
  │ Topic: office/climate/heating_active    │
  │ Payload: "true"                         │
  │ Retain: true                            │
  └─────────────────────────────────────────┘
                    ↓
  ┌─────────────────────────────────────────┐
  │ Topic: office/climate/target_temp       │
  │ Payload: "21.0"                         │
  │ Retain: true                            │
  └─────────────────────────────────────────┘
                    ↓
  ┌─────────────────────────────────────────┐
  │ Topic: office/events/latest             │
  │ Payload: {                              │
  │   "timestamp": "2025-10-28T08:05:00Z",  │
  │   "type": "heating_started",            │
  │   "room_temp": 18.2,                    │
  │   "target_temp": 21.0,                  │
  │   "mode": "door_closed"                 │
  │ }                                       │
  │ Retain: true                            │
  └─────────────────────────────────────────┘
                    ↓
  ┌─────────────────────────────────────────┐
  │ Topic: office/climate/intensity         │
  │ Payload: "75"  (PID output, %)          │
  │ Retain: true                            │
  └─────────────────────────────────────────┘
                    ↓
  THERMOSTAT RECEIVES COMMAND (via Zigbee2MQTT):
  zigbee2mqtt/MoesThermostatOffice01/set
  {"system_mode": "heat", "occupied_heating_setpoint": 21.0}
                    ↓
  NOTIFICATION PUBLISHED (optional):
  Topic: office/notifications/last_sent
  Payload: {"type": "heating_started", "sent_to_device": null}

  (No phone notification - only informational log event)
```

---

## Error Handling & Fallback States

```
ERROR SCENARIO              DETECTION               FALLBACK ACTION         NOTIFICATION
──────────────────────────────────────────────────────────────────────────────────────
Thermostat offline         Device unavailable      Disable heating         Critical alert
                          for 10+ min             commands                 sent immediately

Presence sensor offline    No updates for 10 min   Assume no presence,      Alert sent,
                                                  go to away mode (18°C)   manual check needed

Outdoor temp sensor        No updates for 30 min   Use last known value,    Warning logged,
unavailable               or stale data            reduce confidence        monitor

Temperature spike (>25°C)  Room exceeds target     Disable heating,         Alert sent,
                          by 2°C+                 investigate cause        log event

Door sensor stuck open     Open state >2 hours     Send repeated alerts,    Escalating
                          with heating active     reduce heating intensity  alerts

MQTT broker offline        Connection lost         Queue messages locally,  Critical alert
                                                  retry on reconnect       sent

Forecast data unavailable  No Met.no data for 2h   Use current conditions,  Warning logged,
                          (internet down)         skip forecast adjustments continue heating

Calendar not responding    Event fetch fails       Skip preheating for now, Warning logged,
                          for 1 hour              manual intervention       monitor

All sensors offline        Multiple failures       Disable all automations, Critical alert,
                          (catastrophic)          require manual restart    suggest diagnostics
```

---

This architecture ensures:
- **Reliability**: Multiple fallbacks and error handling
- **Transparency**: Every action logged and traceable
- **Efficiency**: Forecast-aware heating optimization
- **Responsiveness**: User notifications within 30 seconds
- **Scalability**: Modular automations allow easy extension
- **Debuggability**: Comprehensive event history for troubleshooting

