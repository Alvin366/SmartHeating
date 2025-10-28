# Office Heating Automation - Quick Reference Guide

**A quick lookup for developers implementing the system**

---

## Key Features at a Glance

### 🌡️ Core Heating
- **Trigger**: Presence detected for >5 minutes
- **Target**: 21°C (configurable via `input_number.office_target_temperature`)
- **Response**: Activate Moes thermostat + underfloor heating
- **Exit**: Target reached OR presence lost >15 min

### 🚪 Door-Aware Control
- **Door Closed**: Use efficient underfloor heating + AC
- **Door Open**: Use YETI hallway heater + thermostat (fast heating)
- **Open Too Long**: Send notification after 10 minutes

### 📅 Calendar Integration
- **Detection**: Google Calendar events with "office", "work", "meeting", "call" keywords
- **Preheating**: Start 30 minutes before event
- **Check Time**: 22:00 daily
- **Manual Entry**: "Working From Home Tomorrow" dashboard button

### 🌦️ Weather Forecast (Met.no)
- **Update**: Hourly from Meteorologisk institutt
- **Response**: Adjust heating intensity based on temperature trends
- **Warming Trend**: Reduce intensity by 20%
- **Cooling Trend**: Increase intensity by 20%
- **Dashboard**: Show 24h forecast + trend analysis

### 📊 Event Logging
- **Capture**: All significant system events with timestamps
- **Storage**: Last 50 events (in-memory) + 7 days (history)
- **Display**: Live feed in dashboard with filtering & export
- **Categories**: Heating, presence, door, temperature, forecast, calendar, notifications, system

### 📱 Smart Notifications
- **Close Door**: When room losing heat and door open >10 min
- **Open Door**: When room cold and YETI could help
- **Passive Heat**: When forecast shows warmth
- **Critical**: Sensor failures, heating errors (immediate)
- **Preferences**: Configurable via dashboard toggles

---

## File Organization

```
/config/
├── OFFICE_HEATING_AUTOMATION_PLAN.md          (Main spec - 1000+ lines)
├── OFFICE_HEATING_PLAN_ENHANCEMENTS.md        (This summary)
├── OFFICE_HEATING_QUICK_REFERENCE.md          (You are here)
├── automations.yaml                            (All automations)
├── scripts.yaml                                (WFH check-in script)
├── input_booleans/
│   └── office_hvac_booleans.yaml              (Existing + new toggles)
├── input_numbers/
│   └── office_hvac_inputs.yaml                (Existing + new parameters)
├── sensors/
│   └── office_hvac_sensors.yaml               (Existing MQTT sensors)
├── blueprints/
│   └── automation/
│       └── office_heating_automation.yaml     (Reusable automation blueprint)
└── office-temperature-controller/
    └── config.yaml                             (External controller config)
```

---

## Entity IDs Quick Lookup

### Heating Devices
```
climate.moes_thermostat_office01               Thermostat control
climate.yeti_hallway                           YETI heater (approx)
```

### Sensors
```
binary_sensor.presence_sensor_office01_presence    Presence detection
sensor.presence_sensor_office01_temperature        Room temperature
sensor.presence_sensor_office01_illuminance        Light level
binary_sensor.door_sensor_office01                 Door open/closed
sensor.gw2000a_temperature                         Outdoor temperature
cover.office_shutter                              Window covering
weather.met_office                                Met.no forecast
```

### Input Controls
```
input_boolean.office_temperature_controller_enabled
input_boolean.office_presence_required_heating
input_boolean.office_calendar_preheating
input_boolean.office_weather_compensation
input_boolean.office_notify_close_door_enabled
input_boolean.office_notify_open_door_enabled
input_boolean.office_notify_passive_heating_enabled
input_boolean.office_notify_critical_only

input_number.office_target_temperature
input_number.office_away_temperature
input_number.office_pid_kp / ki / kd
input_number.office_tolerance
input_number.office_manual_override_duration
input_number.office_door_open_alert_minutes
input_number.office_forecast_lookahead_hours
```

### MQTT Publish Topics (From Automations)
```
office/climate/current_temp
office/climate/target_temp
office/climate/heating_active
office/climate/mode
office/climate/intensity

office/presence/detected
office/presence/duration_sec

office/door/open

office/outdoor/temperature

office/events/latest
office/events/count_today
office/events/log_json

office/weather/forecast/temp_now
office/weather/forecast/temp_1h
office/weather/forecast/trend_2h
office/weather/forecast/status

office/notifications/pending
office/notifications/last_sent
office/notifications/last_action
office/notifications/response_time
```

---

## Automation Checklist

### Phase 1: Core Heating (Week 1)
- [ ] `automations_office_heating_main.yaml` - Presence detection trigger
- [ ] `automations_office_heating_climate.yaml` - Temperature monitoring
- [ ] `automations_office_heating_door.yaml` - Door state handling
- [ ] `automations_office_heating_away.yaml` - Absence detection
- [ ] `automations_office_heating_override.yaml` - Manual override

### Phase 2: Calendar & Forecast (Week 2)
- [ ] `automations_office_heating_calendar.yaml` - Daily calendar check
- [ ] `automations_office_heating_preheat.yaml` - Preheating activation
- [ ] `automations_office_heating_forecast.yaml` - Forecast analysis & adjust
- [ ] `scripts_office_wfh_checkin.yaml` - Create calendar entry script

### Phase 3: Notifications & Logging (Week 3)
- [ ] `automations_office_heating_close_door.yaml` - Close door alerts
- [ ] `automations_office_heating_open_door.yaml` - Open door suggestions
- [ ] `automations_office_heating_passive.yaml` - Passive heating suggestions
- [ ] `automations_office_heating_logging.yaml` - Event logging
- [ ] `automations_office_heating_response.yaml` - Response tracking

### Phase 4: Dashboard (Week 4)
- [ ] Create office room view in Lovelace
- [ ] Add temperature status cards
- [ ] Add climate control cards
- [ ] Add occupancy status cards
- [ ] Add event log card with filters
- [ ] Add weather forecast section
- [ ] Add work schedule section
- [ ] Add system settings (collapsible)

### Phase 5: Testing (Week 5)
- [ ] End-to-end heating scenario
- [ ] Calendar event detection & preheating
- [ ] Notification delivery and user responses
- [ ] Forecast data fetching and adjustments
- [ ] Event log accuracy
- [ ] Sensor failure handling
- [ ] Performance metrics

---

## Critical YAML Templates

### Basic Automation Structure
```yaml
- id: office_heating_[action]
  alias: Office Heating - [Action Name]
  description: [What this does]
  triggers:
    - [trigger definition]
  conditions:
    - [conditions]
  actions:
    - service: [service]
      target:
        entity_id: [entity]
      data:
        [data]
    - service: mqtt.publish
      data:
        topic: office/climate/[topic]
        payload: "{{ state_attr(...) }}"
```

### MQTT Publish Template
```yaml
- service: mqtt.publish
  data:
    topic: office/events/latest
    payload_template: >
      {
        "timestamp": "{{ now().isoformat() }}",
        "type": "heating_started",
        "room_temp": {{ states('sensor.presence_sensor_office01_temperature') }},
        "target_temp": {{ states('input_number.office_target_temperature') }}
      }
    retain: true
```

### Event Notification Template
```yaml
- service: notify.mobile_app_nokia_xr21
  data:
    title: "⚠️ Office Door Open"
    message: "Close the office door for efficient heating\nCurrent: {{ states('sensor.presence_sensor_office01_temperature') }}°C | Target: {{ states('input_number.office_target_temperature') }}°C"
    data:
      actions:
        - action: office_door_confirmed
          title: "Door Closed"
        - action: office_door_remind
          title: "Remind Later"
```

---

## Response Action Handlers

### Notification Response Automation
```yaml
- id: office_heating_notification_response
  alias: Office Heating - Notification Response
  triggers:
    - platform: event
      event_type: mobile_app_notification_action
      event_data:
        action: office_door_confirmed
  actions:
    - service: mqtt.publish
      data:
        topic: office/notifications/last_action
        payload: "confirmed"
    - service: mqtt.publish
      data:
        topic: office/notifications/response_time
        payload: "{{ (now() - as_datetime(trigger.event.data.timestamp)).total_seconds() }}"
    - service: logbook.log
      data:
        name: Office Heating
        message: "User confirmed door closed action"
```

---

## Testing Checklist

### Manual Testing
- [ ] Trigger presence sensor → verify heating starts
- [ ] Open/close door → verify heater switches
- [ ] Set calendar event with "office" keyword → verify preheating
- [ ] Click "Working From Home Tomorrow" → verify calendar entry created
- [ ] Manually set outdoor temp to warming → verify heating reduces
- [ ] Send notification → verify action buttons work
- [ ] Check event log → verify all events captured

### Sensor Testing
- [ ] Presence sensor reports correctly
- [ ] Door sensor detects open/close
- [ ] Temperature sensor reads accurate
- [ ] Outdoor sensor reports temperature
- [ ] Met.no forecast data updates hourly
- [ ] MQTT broker receives all published messages

### Automation Testing
- [ ] Heating activation within 10 seconds of trigger
- [ ] Notifications sent within 30 seconds of condition
- [ ] Calendar check runs at 22:00 daily
- [ ] Forecast updates hourly
- [ ] Events logged with proper format
- [ ] Overrides work and expire correctly

---

## Troubleshooting Flow

```
Heating not working?
├─ Is heating enabled? (check toggle)
├─ Is thermostat responding? (check Zigbee status)
├─ Is presence detected? (check sensor)
├─ Is room temp correct? (check sensor reading)
└─ Check automations.yaml errors

Notifications not arriving?
├─ Is notification service configured?
├─ Is device available? (check Home Assistant)
├─ Are notifications enabled? (check toggles)
├─ Is time outside quiet hours?
└─ Check notification service logs

Forecast not updating?
├─ Is Met.no integration installed?
├─ Is weather entity available?
├─ Check internet connectivity
├─ Check integration logs
└─ Verify entity name (weather.met_*)

Event log empty?
├─ Is event logging automation enabled?
├─ Are MQTT topics being published?
├─ Check MQTT broker connectivity
└─ Verify automation triggers are firing
```

---

## Performance Tips

1. **MQTT Publishing**: Use `retain: true` only for state, not frequent updates
2. **Event Log**: Trim to 50 entries for dashboard performance
3. **Forecast Checks**: Cache forecast data, check only hourly
4. **Notifications**: Queue notifications to prevent spam (max 1 per 5 min)
5. **Automations**: Use `mode: queued` with max 10 to handle concurrency

---

## Documentation References

**Main Spec**: `/config/OFFICE_HEATING_AUTOMATION_PLAN.md`
**Enhancements**: `/config/OFFICE_HEATING_PLAN_ENHANCEMENTS.md`
**This Guide**: `/config/OFFICE_HEATING_QUICK_REFERENCE.md`

**Home Assistant Docs**:
- Automations: https://www.home-assistant.io/docs/automation/
- MQTT: https://www.home-assistant.io/integrations/mqtt/
- Met.no: https://www.home-assistant.io/integrations/metno/
- Mobile Notifications: https://www.home-assistant.io/integrations/mobile_app/

---

## Support & Notes

**Known Limitations**:
- Single room (extendable to multiple rooms in future)
- Requires Google Calendar integration
- Met.no integration needs internet access
- MQTT broker required for full feature set

**Future Enhancements**:
- AI learning for PID tuning
- Multi-zone heating coordination
- Cost tracking and optimization
- Predictive heating based on patterns
- Integration with other home zones

---

**Version**: 1.0
**Last Updated**: 2025-10-28
**Status**: Ready for Phase 1 Implementation
