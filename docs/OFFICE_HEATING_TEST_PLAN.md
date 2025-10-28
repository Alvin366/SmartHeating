# Office Heating Automation - Comprehensive Test Plan

**Version**: 1.0
**Created**: 2025-10-28
**Purpose**: Define all test scenarios for office heating automation system
**Status**: Ready for execution

---

## Executive Summary

This document defines comprehensive test cases for all use cases in the office heating automation system. Tests are organized by:
- **Functional Areas**: Heating, calendar, weather, notifications, logging
- **Test Types**: Unit, integration, end-to-end, performance
- **Use Cases**: 6 primary scenarios + edge cases
- **Success Criteria**: Measurable outcomes for each test

---

## Test Scope & Coverage

### In Scope
✅ Presence detection and heating activation
✅ Temperature monitoring and control
✅ Door state handling and YETI switching
✅ Calendar event detection and preheating
✅ Weather forecast integration and adjustment
✅ Event logging and MQTT publishing
✅ Phone notifications and user responses
✅ Away mode and manual overrides
✅ Dashboard display and controls

### Out of Scope
❌ Zigbee2MQTT hardware pairing (assume devices paired)
❌ Home Assistant core stability
❌ Google Calendar API reliability
❌ Met.no API availability
❌ Network connectivity issues

### Test Environment
- **Platform**: Home Assistant Yellow with CM4
- **Zigbee Network**: Zigbee2MQTT (Channel 11)
- **MQTT Broker**: Mosquitto
- **Weather Service**: Meteorologisk institutt (Met.no)
- **Calendar**: Google Calendar
- **Notification Device**: Nokia XR21

---

## Test Case Organization

```
TEST PLAN
├── TEST SUITE 1: Heating Activation & Control
│   ├── TC-HEAT-001: Basic presence detection trigger
│   ├── TC-HEAT-002: Temperature threshold validation
│   ├── TC-HEAT-003: Door state switching
│   ├── TC-HEAT-004: YETI heater activation
│   └── TC-HEAT-005: Heating intensity control
│
├── TEST SUITE 2: Door Management
│   ├── TC-DOOR-001: Door open detection
│   ├── TC-DOOR-002: Door open alert timing
│   ├── TC-DOOR-003: Close door notification
│   ├── TC-DOOR-004: User confirmation response
│   └── TC-DOOR-005: Heating strategy switch
│
├── TEST SUITE 3: Temperature Control
│   ├── TC-TEMP-001: Target temperature reached
│   ├── TC-TEMP-002: Temperature overshoot
│   ├── TC-TEMP-003: Slow heating detection
│   ├── TC-TEMP-004: Sensor failure handling
│   └── TC-TEMP-005: PID tuning validation
│
├── TEST SUITE 4: Calendar Integration
│   ├── TC-CAL-001: Event detection
│   ├── TC-CAL-002: Keyword matching
│   ├── TC-CAL-003: Preheating start time
│   ├── TC-CAL-004: WFH check-in button
│   └── TC-CAL-005: Calendar entry creation
│
├── TEST SUITE 5: Weather & Forecast
│   ├── TC-WEATHER-001: Forecast data fetch
│   ├── TC-WEATHER-002: Temperature trend analysis
│   ├── TC-WEATHER-003: Heating intensity adjustment
│   ├── TC-WEATHER-004: Passive heating suggestion
│   └── TC-WEATHER-005: Forecast display accuracy
│
├── TEST SUITE 6: Notifications
│   ├── TC-NOTIF-001: Close door alert
│   ├── TC-NOTIF-002: Open door suggestion
│   ├── TC-NOTIF-003: Passive heating tip
│   ├── TC-NOTIF-004: Action button response
│   └── TC-NOTIF-005: Critical alert delivery
│
├── TEST SUITE 7: Event Logging
│   ├── TC-LOG-001: Event capture
│   ├── TC-LOG-002: MQTT publishing
│   ├── TC-LOG-003: Event filtering
│   ├── TC-LOG-004: Data export
│   └── TC-LOG-005: Log persistence
│
├── TEST SUITE 8: Absence & Away Mode
│   ├── TC-AWAY-001: No presence timeout
│   ├── TC-AWAY-002: Away mode activation
│   ├── TC-AWAY-003: Away temperature setting
│   ├── TC-AWAY-004: Heating reduction
│   └── TC-AWAY-005: Return to active
│
└── TEST SUITE 9: Manual Override & Controls
    ├── TC-OVERRIDE-001: Override activation
    ├── TC-OVERRIDE-002: Manual temperature set
    ├── TC-OVERRIDE-003: Override timeout
    ├── TC-OVERRIDE-004: Override cancellation
    └── TC-OVERRIDE-005: Mode switching
```

---

## TEST SUITE 1: Heating Activation & Control

### TC-HEAT-001: Basic Presence Detection Trigger

**Objective**: Verify heating activates when presence detected for >5 minutes

**Preconditions**:
- Heating enabled: input_boolean.office_temperature_controller_enabled = ON
- Room temp: 18°C (below target 21°C)
- Outdoor temp: 8°C (below room temp)
- Door: Closed
- No presence currently

**Test Steps**:
1. Trigger motion sensor: binary_sensor.presence_sensor_office01_presence → ON
2. Wait 1 minute - verify no heating action
3. Wait additional 4 minutes (total 5+ minutes)
4. Check thermostat state

**Expected Results**:
- At 1 minute: No heating action triggered
- At 5+ minutes:
  - Moes thermostat receives set_heat command
  - climate.moes_thermostat_office01 mode = "heat"
  - heating_active MQTT topic = "true"
  - Event logged: "Heating Activated"
  - Event icon: 🔥

**Success Criteria**:
- ✅ Heating starts within 10 seconds of 5-min threshold
- ✅ No false triggers before 5 minutes
- ✅ MQTT event published
- ✅ Dashboard shows heating active status

**Notes**:
- May need to simulate time passing in Home Assistant
- Use development tools to set presence sensor state

---

### TC-HEAT-002: Temperature Threshold Validation

**Objective**: Verify heating only activates when room < target temp AND outdoor < room temp

**Test Scenario A - Room Already Warm**:

**Preconditions**:
- Presence: Detected (5+ min)
- Room temp: 21.5°C (above target)
- Outdoor temp: 8°C
- Heating enabled

**Test Steps**:
1. Trigger motion (5+ min presence)
2. Check thermostat state

**Expected Results**:
- No heating command sent
- MQTT heating_active = "false"
- Event logged: "Heating Not Required"

---

**Test Scenario B - Outdoor Warmer Than Room**:

**Preconditions**:
- Presence: Detected (5+ min)
- Room temp: 18°C (below target)
- Outdoor temp: 22°C (warmer than room!)
- Heating enabled

**Test Steps**:
1. Trigger motion (5+ min presence)
2. Check thermostat state

**Expected Results**:
- No heating command sent
- MQTT heating_active = "false"
- Event logged: "Outdoor Temp Higher - No Heating"
- Dashboard: Passive heating opportunity indicated

---

**Test Scenario C - All Conditions Met**:

**Preconditions**:
- Presence: Detected (5+ min)
- Room temp: 18°C (below target)
- Outdoor temp: 8°C (below room)
- Heating enabled

**Test Steps**:
1. Trigger motion (5+ min presence)
2. Check thermostat state

**Expected Results**:
- Heating activates immediately
- All conditions from TC-HEAT-001 met

---

### TC-HEAT-003: Door State Switching

**Objective**: Verify heating strategy changes based on door state

**Test Scenario A - Door Closed (Sealed Room)**:

**Preconditions**:
- Presence detected, heating conditions met
- Door sensor: closed (binary_sensor.door_sensor_office01 = "off")

**Test Steps**:
1. Activate heating trigger
2. Record thermostat commands
3. Check YETI heater state

**Expected Results**:
- Thermostat set to heat mode
- Underfloor heating valve: OPEN
- YETI heater: OFF
- Target temp: 21°C (normal)
- Mode: "door_closed"
- MQTT: office/climate/mode = "door_closed"

---

**Test Scenario B - Door Opens During Heating**:

**Preconditions**:
- Heating active with door closed
- Room temp: 19°C

**Test Steps**:
1. Simulate door open: binary_sensor.door_sensor_office01 = "on"
2. Wait 5 seconds
3. Check heater state

**Expected Results**:
- YETI heater: ON (within 10 seconds)
- Thermostat: Still active (lower priority)
- Target temp: 22°C (increased by 1°C)
- Mode: "door_open"
- MQTT: office/climate/mode = "door_open"
- Event logged: "Door Open - Fast Heating Mode"

---

**Test Scenario C - Door Closes During Open-Mode Heating**:

**Preconditions**:
- Heating active, door open, YETI running
- Room temp: 19.5°C

**Test Steps**:
1. Simulate door close: binary_sensor.door_sensor_office01 = "off"
2. Wait 5 seconds
3. Check YETI state

**Expected Results**:
- YETI heater: OFF (within 10 seconds)
- Thermostat: Primary heating
- Target temp: 21°C (back to normal)
- Mode: "door_closed"
- Event logged: "Door Closed - Efficient Heating Mode"

---

### TC-HEAT-004: YETI Heater Activation

**Objective**: Verify YETI heater operates correctly in fast-heating scenarios

**Preconditions**:
- YETI device available and responding
- Door: Open
- Presence: Detected (5+ min)
- Room temp: 17°C (very cold)
- Heating enabled

**Test Steps**:
1. Simulate heating trigger conditions
2. Verify YETI receives command
3. Monitor YETI state changes
4. Verify duration limits

**Expected Results**:
- YETI command sent within 10 seconds
- YETI state changes to "heating"
- Temperature rises 2°C in 10 minutes (fast heating)
- MQTT: office/climate/yeti_active = "true"
- Event logged: "YETI Heater Activated"

**Additional Checks**:
- ✅ YETI doesn't overheat room
- ✅ Switches to efficient mode when door closes
- ✅ YETI respects manual override
- ✅ YETI status in dashboard updates

---

### TC-HEAT-005: Heating Intensity Control

**Objective**: Verify PID-based heating intensity adjustments

**Preconditions**:
- Heating active, door closed
- Target: 21°C
- Room temp: 18°C
- PID parameters: Kp=1.0, Ki=0.1, Kd=0.05

**Test Steps**:
1. Calculate expected PID output: (21-18)*Kp = 3%
2. Observe thermostat heating intensity
3. Monitor as room temp changes

**Expected Results**:
- Initial intensity: ~30% (based on PID)
- As room warms (19°C): intensity decreases to ~20%
- As room warms (20°C): intensity decreases to ~10%
- At target (21°C ±0.5): intensity near 0%
- MQTT: office/climate/intensity updates every 2 min

**Adjustment Tests**:
- Change Kp: Verify intensity changes proportionally
- Change Ki: Verify integral accumulation works
- Change Kd: Verify overshoot is prevented

---

## TEST SUITE 2: Door Management

### TC-DOOR-001: Door Open Detection

**Objective**: Verify door sensor accurately reports state

**Test Steps**:
1. Close door - verify sensor = "off"
2. Open door - verify sensor = "on" (within 2 sec)
3. Partially open door - verify sensor = "on"
4. Slam door - verify state change detected
5. Check MQTT topic updates

**Expected Results**:
- State changes reported within 2 seconds
- binary_sensor.door_sensor_office01 accurate
- MQTT office/door/open reflects state
- No false positives/negatives

---

### TC-DOOR-002: Door Open Alert Timing

**Objective**: Verify alert sent after 10 minutes of continuous door open

**Preconditions**:
- Heating active, door closed
- Room losing heat condition present

**Test Steps**:
1. Open door at T=0
2. Wait 5 minutes - verify no alert sent
3. Wait 5 more minutes (T=10) - verify alert sent
4. Check notification service logs

**Expected Results**:
- T=5 min: No notification
- T=10 min: Notification sent within 30 seconds
- Message contains: "Close the office door"
- Action buttons: [Door Closed], [Remind Later], [Ignore]
- Event logged: "Close Door Alert Sent"

**Additional Scenarios**:
- Door closes at 9 min - no alert sent ✅
- Door reopens after alert - another alert after 10 min ✅
- User closes door - alert cleared ✅

---

### TC-DOOR-003: Close Door Notification Content

**Objective**: Verify notification message includes relevant data

**Preconditions**:
- Door open 10+ minutes
- Room temp: 18°C
- Target: 21°C
- Heat loss rate: High

**Test Steps**:
1. Trigger alert notification
2. Capture notification content
3. Verify all data fields

**Expected Results**:
- Title: "⚠️ Office Door Open"
- Message includes:
  - "Close the office door for efficient heating"
  - Current temperature: "18°C"
  - Target temperature: "21°C"
  - Heat loss indicator: "High"
- Action buttons functional
- Data formatted correctly

---

### TC-DOOR-004: User Confirmation Response

**Objective**: Verify user action responses are captured

**Preconditions**:
- Close door alert sent
- User has 3 options: Close, Remind, Ignore

**Test Steps**:
1. User clicks "Door Closed" button
2. Capture response in Home Assistant
3. Check event log entry
4. Verify no follow-up alert immediately

**Expected Results**:
- Response logged: action="office_door_confirmed"
- Event type: "notification_user_response"
- Response time tracked (seconds)
- Timestamp recorded
- MQTT office/notifications/last_action = "confirmed"
- Door closed alert suppressed for 1 hour

---

**Alternative Responses**:

**"Remind Later" Button**:
- Alert re-triggered after 30 minutes
- Event logged: "User deferred alert"
- No immediate action

**"Ignore" Button**:
- Alert suppressed for 2 hours
- Event logged: "User ignored alert"
- New alert sent only if conditions change

---

### TC-DOOR-005: Heating Strategy Switch on Door Action

**Objective**: Verify heating adapts immediately to door state changes

**Preconditions**:
- Heating active, door closed, temp 19°C
- YETI available

**Test Steps**:
1. Open door → heating strategy changes
2. Verify YETI activates within 10 sec
3. Verify underfloor heating (lower priority)
4. Verify target temp increases to 22°C
5. Close door → heating strategy changes back
6. Verify YETI deactivates within 10 sec
7. Verify underfloor heating (primary)
8. Verify target temp returns to 21°C

**Expected Results**:
- Strategy switch: < 10 seconds
- YETI state follows door state
- Temperature targets adjust correctly
- Intensity recalculates for new target
- Events logged: "Strategy Changed"

---

## TEST SUITE 3: Temperature Control

### TC-TEMP-001: Target Temperature Reached

**Objective**: Verify heating stops when target temperature reached

**Preconditions**:
- Heating active, door closed
- Room temp: 20°C, target: 21°C
- Thermostat responding

**Test Steps**:
1. Monitor room temperature rise
2. Record time from 20°C to 21°C
3. Verify heating action at 21°C

**Expected Results**:
- Room reaches 21°C within 10 minutes
- At 21.0°C: heating intensity drops to near 0%
- At 21.5°C: heating stops (outside tolerance)
- Event logged: "Target Temperature Reached"
- MQTT heating_active = "false"
- Icon: ❄️ (cooling/idle mode)

**Success Criteria**:
- ✅ Response time appropriate
- ✅ No overshoot (stays <21.5°C)
- ✅ Maintains temperature ±0.5°C

---

### TC-TEMP-002: Temperature Overshoot

**Objective**: Verify system prevents significant overshoot

**Preconditions**:
- Heating active with high intensity
- Target: 21°C
- Room temp: 20.8°C

**Test Steps**:
1. Monitor as room approaches target
2. Verify intensity decreases as target nears
3. Check for overshoot > 0.5°C

**Expected Results**:
- Temperature approaches 21°C gradually
- No overshoot > 0.5°C (max 21.5°C)
- PID derivative term prevents overshoot
- Event logged if overshoot detected

**If Overshoot Occurs**:
- ✅ Recommend increasing Kd value
- ✅ Test after tuning
- ✅ Log overshoot data for analysis

---

### TC-TEMP-003: Slow Heating Detection

**Objective**: Verify system detects and alerts on heating failures

**Preconditions**:
- Heating active for 20 minutes
- Expected room temp: 20°C
- Actual room temp: 17°C (slow heating)

**Test Steps**:
1. Start heating at T=0
2. Monitor temperature every 2 minutes
3. At T=15 min, check if heating speed is adequate
4. At T=20 min, verify alert if progress stalled

**Expected Results**:
- T=10 min: Room should reach ~19.5°C
- T=20 min: Room should reach ~21°C
- If heating slower: Warning logged
- If heating stalled (no change 10 min): Alert sent
- Event: "Slow Heating Detected"
- Suggestions in log: Check YETI, verify thermostat

**Critical Case**:
- If no heating after 30 min: Critical alert sent
- Action: Disable automation, manual check required

---

### TC-TEMP-004: Sensor Failure Handling

**Objective**: Verify system gracefully handles sensor failures

**Test Scenario A - Temperature Sensor Offline**:

**Preconditions**:
- Heating active
- Temperature sensor responding normally

**Test Steps**:
1. Simulate sensor offline: No updates for 10 minutes
2. Monitor automation behavior
3. Check alert generation

**Expected Results**:
- After 10 min no update: Warning logged
- After 15 min: Critical alert sent to phone
- Message: "Temperature sensor offline - manual check needed"
- Automations disabled (safe fail)
- Event: "Sensor Offline - ❌"

**Recovery**:
- Sensor comes back online
- User confirms in dashboard
- Automations resume

---

**Test Scenario B - Outdoor Temperature Sensor Offline**:

**Preconditions**:
- Forecast and outdoor temp available
- Outdoor sensor goes offline

**Test Steps**:
1. Simulate outdoor sensor offline
2. Verify heating continues
3. Check fallback behavior

**Expected Results**:
- Heating continues (not dependent on current outdoor)
- Uses last known outdoor temp value
- Forecast data used instead
- Warning logged: "Outdoor sensor stale"
- No critical alert (less important)

---

### TC-TEMP-005: PID Tuning Validation

**Objective**: Verify PID parameters affect heating correctly

**Test with Default Values** (Kp=1.0, Ki=0.1, Kd=0.05):

**Test Steps**:
1. Start heating from 18°C to 21°C
2. Record temperature curve
3. Measure: time to reach, overshoot, settle time

**Expected Results**:
- Time to reach 21°C: ~10 minutes
- Overshoot: 0-0.5°C
- Settle time: <2 minutes

---

**Test with Increased Kp** (Kp=1.5):

**Test Steps**:
1. Change input_number.office_pid_kp = 1.5
2. Repeat heating test
3. Compare results

**Expected Results**:
- Faster response (reach in 8 min vs 10 min)
- Potential slight overshoot
- Better tracking of target changes

---

**Test with Increased Kd** (Kd=0.1):

**Test Steps**:
1. Change input_number.office_pid_kd = 0.1
2. Repeat heating test
3. Check overshoot reduction

**Expected Results**:
- Reduced overshoot (<0.2°C)
- Slightly slower approach to target
- Better damping of oscillations

---

## TEST SUITE 4: Calendar Integration

### TC-CAL-001: Calendar Event Detection

**Objective**: Verify system detects office-related calendar events

**Preconditions**:
- Google Calendar configured
- Internet connectivity available
- Daily calendar check set for 22:00

**Test Steps**:
1. Create event: "Office Meeting" at 09:00 tomorrow
2. Wait until 22:00 (calendar check time)
3. Check if event detected in Home Assistant
4. Verify in MQTT office/calendar/next_event

**Expected Results**:
- Event detected within 5 minutes of check time
- Event name: "Office Meeting"
- Event start: "2025-10-29T09:00:00Z"
- MQTT topic updated with event details
- Event logged: "Calendar Event Detected"

**Additional Verification**:
- ✅ Entity state updated: sensor.office_calendar_next_event
- ✅ Preheating timer calculated (30 min before)
- ✅ MQTT: office/calendar/event_start contains ISO timestamp

---

### TC-CAL-002: Keyword Matching

**Objective**: Verify only office-related events trigger preheating

**Test Scenario A - Office Event (Should Match)**:
- Event: "Office Meeting" → Match ✅
- Event: "Work Review" → Match ✅
- Event: "Team Call" → Match ✅
- Event: "WFH Day" → Match ✅
- Event: "Meeting with Client" → Match ✅

**Test Steps for Each**:
1. Create event with keyword
2. Wait for calendar check
3. Verify event detection

**Expected Results**:
- All office-related events detected
- MQTT: office/calendar/next_event populated
- Preheating scheduled

---

**Test Scenario B - Non-Office Event (Should Not Match)**:
- Event: "Dentist Appointment" → No match ❌
- Event: "Doctor Visit" → No match ❌
- Event: "Lunch with Friends" → No match ❌
- Event: "Personal" → No match ❌

**Test Steps**:
1. Create non-office event
2. Wait for calendar check
3. Verify no preheating

**Expected Results**:
- No preheating scheduled
- MQTT: office/calendar/next_event remains empty
- Event logged: "Non-office event - ignored"

---

**Test Scenario C - Multiple Keywords in One Event**:
- Event: "Office team meeting call with Mike"
- Keywords: "Office" + "call" + "meeting"

**Expected Results**:
- Event detected (matches multiple keywords)
- Single preheating scheduled (not duplicated)
- All keywords recorded in event log

---

### TC-CAL-003: Preheating Start Time Calculation

**Objective**: Verify preheating starts 30 minutes before event

**Preconditions**:
- Office Meeting scheduled: 09:00
- Preheat duration: 30 minutes
- Current time: 08:00

**Test Steps**:
1. Create event: "Office Meeting" at 09:00
2. Wait for calendar check (22:00 previous day)
3. Verify preheat timer set for 08:30
4. Wait until 08:30
5. Verify heating activation

**Expected Results**:
- Preheat start time: 08:30 (30 min before)
- At 08:30: Heating activates automatically
- Target temp: 21°C
- Event logged: "Preheating for Office Meeting"
- Icon: 📅 (calendar event)
- MQTT: office/preheat/active = "true"

**Edge Case - Early Morning Event**:
- Event: 07:00 (early meeting)
- Preheat would be: 06:30
- Test verification: Heating starts at 06:30

---

### TC-CAL-004: WFH Check-in Button

**Objective**: Verify dashboard button creates calendar entry

**Preconditions**:
- Dashboard available
- Work From Home section visible
- Google Calendar writable

**Test Steps**:
1. Click "Working From Home Tomorrow" button
2. Verify confirmation message
3. Check Google Calendar for new event
4. Verify event properties

**Expected Results**:
- Button click processed
- Success notification: "✅ Calendar entry created"
- New calendar event visible:
  - Title: "WFH - Office" (or similar)
  - Date: Tomorrow
  - Time: 09:00 - 17:00
  - Tags: ["wfh", "office"]
- Event triggers preheating next morning at 08:30
- Event logged: "WFH Check-in"

**Failure Case**:
- Calendar write fails
- Error message displayed: "Failed to create calendar event"
- Event logged: "Calendar Creation Failed"
- Retry option available

---

### TC-CAL-005: Calendar Entry Creation (via Button)

**Objective**: Verify calendar entry properties and triggers

**Preconditions**:
- WFH button clicked successfully
- Calendar entry created for tomorrow 09:00-17:00

**Test Steps**:
1. Verify calendar entry exists
2. Check entry properties
3. Next morning, wait for preheating trigger
4. Verify heating activates at 08:30

**Expected Results**:
- Calendar entry created with:
  - ✅ Title includes "office" keyword
  - ✅ Time: 09:00 - 17:00
  - ✅ Tags/description: "wfh"
  - ✅ Visible in Google Calendar
- Next morning at 08:30:
  - ✅ Calendar check detects event
  - ✅ Heating activates
  - ✅ Event logged: "Preheating for WFH Day"
  - ✅ Dashboard shows "Preheating for Office Meeting"

---

## TEST SUITE 5: Weather & Forecast

### TC-WEATHER-001: Forecast Data Fetch

**Objective**: Verify Met.no forecast data fetches and updates hourly

**Preconditions**:
- Met.no integration installed
- Weather entity available: weather.met_office
- Internet connectivity available

**Test Steps**:
1. Verify weather entity exists
2. Check forecast attribute: state_attr('weather.met_office', 'forecast')
3. Wait 1 hour
4. Verify forecast data updates
5. Check timestamps

**Expected Results**:
- weather.met_office entity available
- forecast attribute contains array of:
  - datetime
  - temperature
  - humidity
  - wind_speed
  - condition
- Forecast updates within ±5 minutes of each hour
- MQTT: office/weather/forecast/last_update reflects update time
- No errors in integration logs

**Data Quality**:
- ✅ Temperature values reasonable (-10 to +40°C)
- ✅ Forecast extends 48+ hours ahead
- ✅ Timestamps valid ISO format

---

### TC-WEATHER-002: Temperature Trend Analysis

**Objective**: Verify system correctly identifies warming/cooling trends

**Test Scenario A - Warming Trend**:

**Preconditions**:
- Current outdoor: 5°C
- Forecast 2h: 8°C (warming)
- Forecast 6h: 12°C (warming continued)

**Test Steps**:
1. Trigger forecast analysis automation
2. Calculate trend: slope of temp change
3. Check detected trend

**Expected Results**:
- Trend detected: "warming"
- MQTT: office/weather/forecast/trend_2h = "warming"
- MQTT: office/weather/forecast/trend_6h = "warming"
- Event logged: "Warming trend detected"
- Dashboard shows trend arrow: ↑

---

**Test Scenario B - Cooling Trend**:

**Preconditions**:
- Current outdoor: 15°C
- Forecast 2h: 12°C (cooling)
- Forecast 6h: 8°C (cooling continued)

**Test Steps**:
1. Trigger forecast analysis
2. Calculate trend
3. Check detected trend

**Expected Results**:
- Trend detected: "cooling"
- MQTT: office/weather/forecast/trend_2h = "cooling"
- MQTT: office/weather/forecast/trend_6h = "cooling"
- Event logged: "Cooling trend detected"
- Dashboard shows trend arrow: ↓

---

**Test Scenario C - Stable Trend**:

**Preconditions**:
- Current outdoor: 10°C
- Forecast 2h: 10.2°C (stable)
- Forecast 6h: 10.5°C (stable)

**Expected Results**:
- Trend detected: "stable"
- MQTT: office/weather/forecast/trend_2h = "stable"
- Dashboard shows trend: ↔

---

### TC-WEATHER-003: Heating Intensity Adjustment

**Objective**: Verify heating adjusts based on forecast trends

**Test Scenario A - Warming Trend Reduces Heating**:

**Preconditions**:
- Heating active, intensity: 75%
- Trend analysis shows warming
- Forecast temp rise: 10°C over 6 hours

**Test Steps**:
1. Forecast analysis triggers
2. Detect warming trend
3. Verify heating intensity reduction
4. Check MQTT update

**Expected Results**:
- Initial intensity: 75%
- After analysis: 60% (20% reduction)
- Calculation: 75% * 0.8 = 60%
- MQTT: office/climate/intensity = "60"
- Event logged: "Forecast adjustment: Warming trend"
- Dashboard shows: "Intensity adjusted -20%"

---

**Test Scenario B - Cooling Trend Increases Heating**:

**Preconditions**:
- Heating active, intensity: 60%
- Trend analysis shows cooling
- Forecast temp drop: 8°C over 6 hours

**Test Steps**:
1. Forecast analysis triggers
2. Detect cooling trend
3. Verify heating intensity increase
4. Check MQTT update

**Expected Results**:
- Initial intensity: 60%
- After analysis: 80% (20% increase)
- Calculation: 60% * 1.2 = 80%
- MQTT: office/climate/intensity = "80"
- Event logged: "Forecast adjustment: Cooling trend"

---

### TC-WEATHER-004: Passive Heating Suggestion

**Objective**: Verify passive heating opportunities are detected

**Test Scenario**:

**Preconditions**:
- Current outdoor: 18°C
- Room temp: 20°C (above outdoor)
- Forecast: Sustained 18°C for 6+ hours
- Shutter: Closed
- Heating: Active

**Test Steps**:
1. Forecast shows sustained warmth
2. Room is warmer than outdoor
3. Trigger notification logic
4. Check suggestion sent

**Expected Results**:
- Condition detected: Passive heating opportunity
- Notification sent: "☀️ Passive Heating Opportunity"
- Message: "Open office shutter? Forecast: 18°C, sunny"
- Action buttons: [Open Shutter], [Keep Closed]
- Event logged: "Passive heating suggestion sent"
- Icon: ☀️

**Not Suggested Cases**:
- ✅ Outdoor temp < room temp (heating needed)
- ✅ Shutter already open (no action needed)
- ✅ Rainy forecast (not sunny)
- ✅ Room already at target (no heating)

---

### TC-WEATHER-005: Forecast Display Accuracy

**Objective**: Verify forecast displays correctly on dashboard

**Preconditions**:
- Dashboard office room view available
- Weather forecast section exists
- Current forecast: 5°C, humidity 60%, wind 8 m/s

**Test Steps**:
1. Open dashboard
2. Check weather section displays
3. Verify data accuracy
4. Check 24-hour chart
5. Check 7-day outlook

**Expected Results**:
- Current conditions displayed:
  - ✅ Temperature: 5°C
  - ✅ Humidity: 60%
  - ✅ Wind speed: 8 m/s
  - ✅ Last updated: (recent timestamp)
- 24-hour forecast:
  - ✅ Hourly temperature line chart
  - ✅ Precipitation probability bars
  - ✅ Wind indicators
- 7-day outlook:
  - ✅ High/low temps per day
  - ✅ Precipitation summary
  - ✅ Weather condition icons

---

## TEST SUITE 6: Notifications

### TC-NOTIF-001: Close Door Alert

**Objective**: Verify close door alert notification sent correctly

**Preconditions**:
- Heating active, door closed
- Room: 18°C (losing heat)
- Notification enabled: input_boolean.office_notify_close_door_enabled = ON

**Test Steps**:
1. Open door
2. Wait 10 minutes
3. Verify notification sent
4. Check notification content
5. Verify action buttons

**Expected Results**:
- T=10 min: Notification sent to Nokia XR21
- Title: "⚠️ Office Door Open"
- Message includes:
  - "Close the office door for efficient heating"
  - Current: 18°C | Target: 21°C | Heat Loss: High
- Action buttons:
  - [Door Closed] - confirm action
  - [Remind Later] - snooze 30 min
  - [Ignore] - suppress 2 hours
- Event logged: "Close Door Alert Sent"
- MQTT: office/notifications/last_sent = {...}

---

### TC-NOTIF-002: Open Door Suggestion

**Objective**: Verify open door for fast heating suggestion sent

**Preconditions**:
- Presence detected
- Room temp: 17°C (very cold)
- Door: Closed
- YETI available and responding
- Outdoor temp: 10°C (reasonable to open)

**Test Steps**:
1. Trigger heating conditions
2. Check if open door would help
3. Verify suggestion notification

**Expected Results**:
- Notification sent: "⚡ Fast Heating Available"
- Message: "Open office door to use hallway YETI heater for 2 minutes"
- Message: "Will reach 21°C 5 minutes faster!"
- Action buttons:
  - [Door Opened] - confirm
  - [No Thanks] - decline
  - [Already Done] - user already opened
- Event logged: "Open Door Suggestion Sent"
- Icon: ⚡

---

### TC-NOTIF-003: Passive Heating Tip

**Objective**: Verify passive heating suggestion sent appropriately

**Preconditions**:
- Room temp: 20°C
- Outdoor: 18°C (warmer than room)
- Forecast: Sunny, 18°C for 6h+
- Shutter: Closed
- Heating: Might turn off soon

**Test Steps**:
1. Detect passive heating opportunity
2. Verify suggestion notification sent
3. Check message content

**Expected Results**:
- Notification sent: "☀️ Passive Heating Available"
- Message: "Open office shutter? Forecast: 18°C, sunny"
- Message: "Could reduce heating need by 40%"
- Action buttons:
  - [Open Shutter] - manual action
  - [Keep Closed] - stay closed
- Event logged: "Passive Heating Suggestion"

---

### TC-NOTIF-004: Action Button Response

**Objective**: Verify user actions on notification buttons recorded

**Test Steps**:
1. Send notification with action buttons
2. User clicks "Door Closed" button
3. Capture action in Home Assistant
4. Verify logging and MQTT

**Expected Results**:
- Action event triggered: event_data.action = "office_door_confirmed"
- Event logged:
  - Type: "notification_user_response"
  - Action: "door_closed"
  - Response time: X seconds
  - Timestamp: ISO format
- MQTT updated:
  - office/notifications/last_action = "confirmed"
  - office/notifications/response_time = "45"
- Alert suppressed for 1 hour
- Next alert only if conditions change

---

**Alternative Responses**:

**"Remind Later" Action**:
- office/notifications/last_action = "deferred"
- Re-alert after 30 minutes
- Event: "User deferred alert"

**"Ignore" Action**:
- office/notifications/last_action = "dismissed"
- Alert suppressed 2 hours
- Event: "User ignored alert"

---

### TC-NOTIF-005: Critical Alert Delivery

**Objective**: Verify critical alerts sent immediately

**Test Scenario A - Thermostat Offline**:

**Preconditions**:
- Thermostat responding normally
- Heating active

**Test Steps**:
1. Simulate thermostat offline
2. No response for 10 seconds
3. Verify critical alert

**Expected Results**:
- Alert sent within 30 seconds
- Message: "⛔ Heating System Error"
- Content: "Thermostat not responding | Check Zigbee connection"
- Action: "Manual intervention needed"
- Alert bypasses quiet hours
- Alert shown immediately on phone

---

**Test Scenario B - Temperature Spike (Overheat)**:

**Preconditions**:
- Heating active
- Room temp: 25°C (4°C above target!)

**Test Steps**:
1. Verify overheat detected
2. Check critical alert sent
3. Verify heating disabled

**Expected Results**:
- Alert: "🔥 Overheating Detected"
- Content: "Room: 25°C | Target: 21°C | Shutting down heating"
- Message: "Check for external heat source"
- Action: Heating automatically disabled
- Event logged: "Critical Alert - Overheat"

---

**Test Scenario C - Sensor Offline**:

**Test Steps**:
1. Simulate temperature sensor offline (10+ min)
2. No data updates received
3. Verify critical alert

**Expected Results**:
- Alert: "❌ Sensor Offline"
- Content: "Office temperature sensor not responding for 10 min"
- Message: "Check device status in Zigbee2MQTT"
- Action: Heating disabled (safe fail)

---

## TEST SUITE 7: Event Logging

### TC-LOG-001: Event Capture

**Objective**: Verify all significant events are captured with complete data

**Test Scenarios**:

**Scenario A - Heating Started Event**:
- Trigger: Presence > 5 min, room < 21°C
- Capture: Timestamp, room temp, target, mode
- Expected: Event object created with all fields
- Verify: All data fields populated correctly

**Scenario B - Door Opened Event**:
- Trigger: Door changes from closed to open
- Capture: Timestamp, door state, heating mode
- Expected: Event logged within 2 seconds
- Verify: State accurately reflects door position

**Scenario C - Forecast Updated Event**:
- Trigger: Hourly forecast update from Met.no
- Capture: Timestamp, trend, temperature change
- Expected: Event logged with forecast details
- Verify: Temperature values match forecast API

---

### TC-LOG-002: MQTT Publishing

**Objective**: Verify events published to MQTT broker

**Test Steps**:
1. Trigger event (e.g., heating started)
2. Monitor MQTT broker
3. Verify message published
4. Check message content

**Expected Results**:
- MQTT topic: office/events/latest
- Payload (JSON):
  ```json
  {
    "timestamp": "2025-10-28T14:30:00Z",
    "event_id": "uuid",
    "type": "heating_started",
    "room_temp": 18.2,
    "target_temp": 21.0,
    "mode": "door_closed"
  }
  ```
- Retain flag: true (for dashboard access)
- Event also published to: office/events/heating_started (counter)
- MQTT QoS: 1 (at least once delivery)

---

### TC-LOG-003: Event Filtering

**Objective**: Verify event log filtering works on dashboard

**Preconditions**:
- Dashboard event log section available
- 50+ events in history
- Events of different types

**Test Steps**:
1. Open event log section
2. Apply filter: "Show all"
3. Verify all events displayed (up to 50)
4. Apply filter: "Errors only"
5. Verify only error events shown
6. Apply filter: "Notifications sent"
7. Verify only notification events shown
8. Apply time filter: "Today"
9. Verify only today's events shown

**Expected Results**:
- Filter "All": Shows last 50 events, newest first
- Filter "Errors": Shows only ❌ events (sensor failures, etc.)
- Filter "Notifications": Shows only ⚠️ notification sent events
- Time "Today": Shows only events from today
- Time "Week": Shows last 7 days
- Time "Month": Shows last 30 days
- Search: Can search by keyword

---

### TC-LOG-004: Data Export

**Objective**: Verify event log can be exported to CSV

**Test Steps**:
1. Open event log section
2. Click "Export to CSV" button
3. Verify file download
4. Check CSV content

**Expected Results**:
- CSV file generated: office_heating_events.csv
- Columns:
  - Timestamp
  - Event Type
  - Event Title
  - Details (JSON)
  - Severity
  - Notification Sent
  - User Response
- Data properly escaped
- All events included (up to 50)
- File downloadable to computer

---

### TC-LOG-005: Log Persistence

**Objective**: Verify event log persists across restarts

**Preconditions**:
- Events logged for several hours
- Event count: 30+ events
- Last event: Heating stopped at 14:30

**Test Steps**:
1. Record event count: 35 events
2. Record last event details
3. Restart Home Assistant
4. Wait for startup complete
5. Check event log again

**Expected Results**:
- After restart: Event log still contains events
- Event count: Still 35 (not lost)
- Last event: Still "Heating stopped" at 14:30
- New events after restart: Added to log
- Total: 35 + new events
- No corruption or data loss

**Retention Verification**:
- 7-day history preserved in Home Assistant
- Events older than 7 days: Cleaned up automatically
- Recent events: Always available on dashboard

---

## TEST SUITE 8: Absence & Away Mode

### TC-AWAY-001: No Presence Timeout

**Objective**: Verify system detects absence after 15 minutes

**Preconditions**:
- Presence detected, heating active
- Last motion: 14:00
- No presence required for: 900 seconds (15 min)

**Test Steps**:
1. Start with presence detected
2. Simulate no motion
3. Wait 5 minutes - check no action
4. Wait 10 more minutes (T=15) - check away activation
5. Verify automations update

**Expected Results**:
- T=5 min: Status still "Present"
- T=10 min: Status still "Present"
- T=15 min: Status changes to "Away"
- Event logged: "Away Mode Activated"
- MQTT: office/climate/mode = "away"
- Target temp: Changes to 18°C
- Heating intensity: Reduced

---

### TC-AWAY-002: Away Mode Activation

**Objective**: Verify system switches to away mode behavior

**Preconditions**:
- Transition to away mode (no presence 15+ min)

**Test Steps**:
1. Verify target temperature change
2. Check heating behavior
3. Verify YETI status
4. Monitor dashboard

**Expected Results**:
- Target temperature: 18°C (away_temperature)
- Heating: Continues but at lower intensity
- YETI heater: OFF (not used in away mode)
- Mode: "away"
- MQTT: office/climate/mode = "away"
- Event: "Away Mode Activated"
- Icon: 🚪

---

### TC-AWAY-003: Away Temperature Setting

**Objective**: Verify away mode uses correct target

**Preconditions**:
- input_number.office_away_temperature = 18.0
- Current mode: Active (21°C)
- Transitioning to: Away mode

**Test Steps**:
1. Trigger away mode
2. Check target temperature value
3. Verify MQTT update
4. Check thermostat receives command

**Expected Results**:
- Target: 18.0°C (from input_number)
- Thermostat set to: 18.0°C
- MQTT: office/climate/target_temp = "18.0"
- Heating continues to maintain 18°C
- Manual temperature adjustment: Still possible

---

### TC-AWAY-004: Heating Reduction

**Objective**: Verify heating reduces in away mode

**Preconditions**:
- Room: 19.5°C, target now 18°C
- Away mode active
- Heating was: 60% intensity

**Test Steps**:
1. Verify away mode activated
2. Check heating intensity
3. Monitor temperature

**Expected Results**:
- Intensity: Reduced to ~15% (mild heating)
- Target: 18°C (lower than active 21°C)
- Room: Allowed to cool slowly
- YETI: OFF
- Thermostat: Minimal valve opening
- Event: "Away Mode - Reducing Heat"

---

### TC-AWAY-005: Return to Active Mode

**Objective**: Verify system resumes active heating when presence returns

**Preconditions**:
- Away mode active (15+ min)
- Room temp: 18°C
- Target: 18°C

**Test Steps**:
1. Trigger motion sensor
2. Wait 5+ minutes
3. Verify heating resumes

**Expected Results**:
- Presence detected: T=0
- Mode: Still "away" for <5 min
- At T=5+ min: Mode changes to "active"
- Target: Changes back to 21°C
- Event: "Return to Active Heating"
- Heating intensity: Increases
- MQTT: office/climate/mode = "door_closed" (or "door_open")
- Icon: 🔥

---

## TEST SUITE 9: Manual Override & Controls

### TC-OVERRIDE-001: Override Activation

**Objective**: Verify manual override can be initiated

**Preconditions**:
- Normal heating active
- override automation enabled
- input_boolean.office_manual_override available

**Test Steps**:
1. Click dashboard: "Enable Manual Override"
2. Set override duration: 60 minutes
3. Verify override activated
4. Check automations response

**Expected Results**:
- input_boolean.office_manual_override = ON
- Override duration: 60 minutes
- Timer started
- Automations disabled:
  - Presence-based activation: OFF
  - Forecast adjustments: OFF
  - Away mode: Suspended
- Event: "Manual Override Activated"
- Notification: "Manual mode - 60 min timer started"
- Current settings: Retained

---

### TC-OVERRIDE-002: Manual Temperature Set

**Objective**: Verify manual temperature adjustment during override

**Preconditions**:
- Override active
- Current target: 21°C
- Automations disabled

**Test Steps**:
1. Click temperature preset: 22°C
2. Verify thermostat receives command
3. Check heating adjusts
4. Monitor no automatic adjustments

**Expected Results**:
- Target: Changes to 22°C
- Thermostat: Set to 22°C
- Heating: Adjusts to reach new target
- No forecast adjustments applied
- No presence changes override
- Override remains active
- Event: "Manual Temperature Set: 22°C"

---

### TC-OVERRIDE-003: Override Timeout

**Objective**: Verify override expires after set duration

**Preconditions**:
- Override active: 60 minutes
- Current time: 14:00
- Timeout: 15:00

**Test Steps**:
1. Verify override active at 14:30
2. Wait until 15:00
3. Check override expires
4. Verify automations resume

**Expected Results**:
- T=14:30: Override still active
- T=15:00: Override expires automatically
- input_boolean.office_manual_override = OFF
- Automations resume:
  - Presence detection: ON
  - Forecast adjustments: ON
  - Away mode: Enabled
- Event: "Manual Override Expired"
- Notification: "Returning to automatic control"
- Target: May change based on current conditions

---

### TC-OVERRIDE-004: Override Cancellation

**Objective**: Verify manual override can be cancelled early

**Preconditions**:
- Override active: 60 minutes remaining
- User wants to cancel

**Test Steps**:
1. Click "Cancel Override" button
2. Verify immediate cancellation
3. Check automations resume

**Expected Results**:
- Override cancelled immediately
- input_boolean.office_manual_override = OFF
- Automations resume immediately
- No delay waiting for timeout
- Event: "Manual Override Cancelled"
- Notification: "Returning to automatic control"
- Target: Recalculated based on current conditions

---

### TC-OVERRIDE-005: Mode Switching

**Objective**: Verify heating mode can be switched during override

**Preconditions**:
- Override active
- Current mode: "door_closed" (underfloor)
- Want to test: "door_open" (YETI)

**Test Steps**:
1. Dashboard: Click "Force Open Door Mode"
2. Verify YETI activates
3. Verify target temp changes
4. Check heating switches
5. Click "Force Closed Door Mode"
6. Verify back to underfloor

**Expected Results**:
- Mode change: Immediate
- Door closed mode:
  - YETI: OFF
  - Underfloor: ON
  - Target: 21°C
- Door open mode:
  - YETI: ON
  - Underfloor: Lower priority
  - Target: 22°C
- Mode reflected in MQTT
- Event logged: "Mode Switched (Manual)"

---

## END-TO-END TEST SCENARIOS

### E2E-001: Complete Workday Heating Cycle

**Scenario**: User working from office with WFH calendar entry

**Timeline**:

**22:00 (Previous Day)**: Calendar Check
- ✅ WFH event detected: "WFH - Office" 09:00-17:00
- ✅ Preheating scheduled for 08:30
- ✅ Event logged: "Calendar Event Detected"

**08:30 (Morning)**: Preheating Starts
- ✅ Heating activates (calendar trigger)
- ✅ Target: 21°C
- ✅ Event: "Preheating for WFH Day"
- ✅ MQTT: office/preheat/active = "true"

**08:45**: Room Warming
- ✅ Room temp: 19°C
- ✅ Heating intensity: 60%
- ✅ Event: Temperature update

**08:50**: Room Ready
- ✅ Room temp: 21°C
- ✅ Heating intensity: 5%
- ✅ Event: "Target Reached - Room Ready"

**09:00**: Work Starts
- ✅ Calendar event begins
- ✅ Presence detection active (maintains heating)
- ✅ Room: 21°C, comfortable
- ✅ Event: "Office Meeting Started"

**12:00 (Noon)**: Cold Front Expected
- ✅ Forecast update: Cooling trend
- ✅ Heating intensity: 75% (increased from 50%)
- ✅ Event: "Forecast Adjustment - Cooling Trend"

**14:00**: Door Opens
- ✅ User opens door for ventilation
- ✅ Heating mode: Switches to "door_open"
- ✅ YETI: Activates
- ✅ Target: Changes to 22°C
- ✅ Event: "Door Opened - Fast Heating"

**14:15**: Door Open Alert
- ✅ Door open 15+ minutes
- ✅ Notification sent: "Close the office door"
- ✅ Action buttons: [Door Closed], [Remind], [Ignore]

**14:20**: User Closes Door
- ✅ User clicks "Door Closed" button
- ✅ Mode: Switches back to "door_closed"
- ✅ YETI: OFF
- ✅ Target: Back to 21°C
- ✅ Event: "User Confirmed - Door Closed"

**17:00**: Work Ends
- ✅ Calendar event ends
- ✅ Room temp: 21°C
- ✅ Presence detection: Still active if user present

**17:15**: User Leaves
- ✅ No motion for 15 minutes
- ✅ Away mode activates
- ✅ Target: 18°C
- ✅ YETI: OFF
- ✅ Heating: Reduced
- ✅ Event: "Away Mode Activated"

**Total Events Logged**: 15+ events
**Success Criteria**: All steps completed as expected

---

### E2E-002: Cold Morning Emergency Heating

**Scenario**: User unexpectedly arrives, room is very cold

**Timeline**:

**07:30**: Unexpected Arrival
- ✅ Motion detected: Presence active
- ✅ Room temp: 16°C (very cold, overnight low)
- ✅ Outdoor: 2°C
- ✅ Door: Closed

**07:35**: Heating Not Yet Active
- ✅ Duration: 5 minutes reached
- ✅ Room < 21°C: ✅
- ✅ Outdoor < Room: ✅
- ✅ Heating activates: Immediate!
- ✅ Event: "Fast Heating Triggered"

**07:37**: Suggestion: Open Door
- ✅ Room very cold (16°C)
- ✅ YETI available
- ✅ Notification: "Open door for fast heating"
- ✅ Message: "Will reach 21°C 5 min faster"

**07:39**: User Opens Door
- ✅ User clicks "Door Opened"
- ✅ YETI activates
- ✅ Heating intensity: 100% (maximum)
- ✅ Target: 22°C
- ✅ Event: "Emergency Fast Heating"

**07:44**: Rapid Heating
- ✅ Room temp: 19°C (3°C in 5 min!)
- ✅ YETI running at full power
- ✅ Underfloor: Also active
- ✅ Intensity: 100%

**07:49**: Target Reached
- ✅ Room temp: 21°C
- ✅ YETI: Reduces to maintain temp
- ✅ Intensity: 30% (maintaining)
- ✅ Event: "Target Reached - Room Comfortable"

**Total Time**: 19 minutes from cold to comfortable
**Success Criteria**: Fast response, effective heating

---

### E2E-003: Passive Solar Heating Day

**Scenario**: Forecast shows warm, sunny day - minimize heating

**Timeline**:

**08:00**: Morning Check
- ✅ Outdoor: 15°C (relatively warm)
- ✅ Forecast: 20°C by noon, sunny
- ✅ Room: 18°C
- ✅ Presence: Not yet detected

**08:30**: Presence Arrives
- ✅ Motion detected
- ✅ Duration: 5+ minutes
- ✅ Heating conditions check:
  - Room < 21°C: ✅
  - Outdoor < Room: ✅
  - Heating: Activates

**08:45**: Forecast Check
- ✅ Warming trend detected
- ✅ Heating intensity: Reduced 20% (60% → 48%)
- ✅ Event: "Forecast Adjustment - Warming Trend"

**11:00**: Passive Heating Opportunity
- ✅ Outdoor: 20°C
- ✅ Room: 20.5°C (nearly at target)
- ✅ Forecast: Sustained warmth
- ✅ Suggestion sent: "Open shutter for passive heating"
- ✅ Could reduce heating by 40%

**11:15**: User Opens Shutter
- ✅ User clicks "Open Shutter"
- ✅ Solar heat enters room
- ✅ Room temp: Starts rising
- ✅ Event: "Passive Solar Heating Active"

**12:00 (Noon)**: Passive Heating Working
- ✅ Room: 21.5°C (at target!)
- ✅ Heating intensity: 0%
- ✅ YETI: OFF
- ✅ Room maintaining temperature with solar
- ✅ Event: "Heating Disabled - Solar Sufficient"

**13:00**: Solar Peak
- ✅ Room: 22°C (slight overshoot from solar)
- ✅ System: Monitoring (no active heating)
- ✅ Event: "Comfortable - Solar Heating"

**15:00**: Solar Weakens
- ✅ Sun angle changing
- ✅ Solar contribution reducing
- ✅ Room temp: 21.2°C (stable)
- ✅ Heating remains off (not needed yet)

**17:00**: Evening Cooling
- ✅ Outdoor: 18°C (cooling)
- ✅ Room: 21°C (stable)
- ✅ Solar: No longer contributing
- ✅ Room losing heat naturally
- ✅ Heating: May activate if trend continues

**Total Events Logged**: 8+ events
**Success Criteria**: Efficient use of solar heat, minimal active heating

---

## Test Execution Matrix

| Test Suite | Priority | Manual | Automated | Duration |
|------------|----------|--------|-----------|----------|
| Suite 1: Heating | Critical | ✅ | ⭕ | 2 hours |
| Suite 2: Door | High | ✅ | ⭕ | 1.5 hours |
| Suite 3: Temperature | Critical | ✅ | ⭕ | 1 hour |
| Suite 4: Calendar | High | ✅ | ❌ | 1 hour |
| Suite 5: Weather | Medium | ✅ | ⭕ | 1.5 hours |
| Suite 6: Notifications | High | ✅ | ❌ | 1 hour |
| Suite 7: Logging | Medium | ✅ | ⭕ | 1 hour |
| Suite 8: Absence | High | ✅ | ⭕ | 1 hour |
| Suite 9: Override | High | ✅ | ⭕ | 1 hour |
| E2E Tests | Critical | ✅ | ❌ | 3 hours |

**Legend**: ✅ = Yes, ❌ = No, ⭕ = Partial

**Total Manual Testing Time**: ~15 hours

---

## Test Data & Mocking

### Sensor Values to Mock

**Presence Sensor**:
```
binary_sensor.presence_sensor_office01_presence:
  - "off" (no presence)
  - "on" (motion detected)
```

**Temperature Sensor**:
```
sensor.presence_sensor_office01_temperature:
  - Values: 16°C, 18°C, 19°C, 20°C, 21°C, 22°C, 25°C
  - Update frequency: Simulate every 30 seconds
```

**Door Sensor**:
```
binary_sensor.door_sensor_office01:
  - "off" (door closed)
  - "on" (door open)
  - Change interval: Immediate
```

**Outdoor Temperature**:
```
sensor.gw2000a_temperature:
  - Values: 2°C, 5°C, 8°C, 10°C, 12°C, 15°C, 18°C
  - Real-time from weather station
```

**Met.no Forecast**:
```
weather.met_office:
  forecast attribute:
    - Hourly data points
    - Temperature, humidity, wind, precipitation
    - Manual override capability for testing
```

---

## Success Criteria Summary

### Overall System
- [ ] All 9 test suites pass (85+ test cases)
- [ ] No critical failures
- [ ] All automations respond within expected times (<10 sec)
- [ ] All MQTT messages published
- [ ] Event log captures all significant events
- [ ] Notifications delivered to phone
- [ ] Dashboard displays all data correctly

### Specific Requirements
- [ ] Heating activates presence >5 min, room <21°C, outdoor <room
- [ ] Temperature control ±0.5°C tolerance
- [ ] Door-aware strategy switching <10 sec
- [ ] Calendar preheating 30 min before events
- [ ] Forecast adjustments ±20% intensity
- [ ] Notifications with action buttons work
- [ ] Event log shows 50 events with filtering
- [ ] Away mode activates after 15 min
- [ ] Override works with timeout

### Performance
- [ ] Automations respond <10 seconds
- [ ] MQTT publish <5 seconds
- [ ] Dashboard refresh <2 seconds
- [ ] Forecast updates hourly
- [ ] No memory leaks after 24 hours
- [ ] CPU usage <10% during operation

---

## Sign-Off

**Test Plan Created**: 2025-10-28
**Ready for Testing**: Yes ✅
**Estimated Duration**: 4-5 days (including multiple scenarios)
**Test Environment**: Production-ready
**Approval Required**: Yes, before Phase 2

---

## Appendix: Test Data Templates

### Event Log Test Data
```json
[
  {
    "timestamp": "2025-10-28T14:30:00Z",
    "type": "heating_started",
    "room_temp": 18.5,
    "target_temp": 21.0,
    "mode": "door_closed"
  },
  {
    "timestamp": "2025-10-28T14:35:00Z",
    "type": "door_opened",
    "room_temp": 19.0,
    "door_state": "open"
  }
]
```

### MQTT Payload Test
```
Topic: office/climate/current_temp
Payload: 19.5

Topic: office/events/latest
Payload: {"timestamp": "...", "type": "...", ...}

Topic: office/notifications/last_sent
Payload: {"type": "close_door_alert", "sent_at": "..."}
```

---

**End of Test Plan**
