# Office Heating Automation - InfluxDB Event Logging & Data Storage

**Version**: 1.0
**Created**: 2025-10-28
**Purpose**: Enhanced event logging with persistent data storage and analytics

---

## Overview

This document specifies the integration of InfluxDB for long-term storage of:
- **Event Logs**: All heating automation events with full context
- **Sensor Data**: Temperature, presence, door, outdoor conditions
- **Forecast Data**: Met.no weather forecasts and trends
- **Performance Metrics**: Response times, heating efficiency, system health

**Benefits**:
- Persistent storage (7+ days instead of in-memory 50 events)
- Time-series analysis and trends
- Historical data for diagnostics
- Performance metrics and analytics
- Dashboard graphs and visualizations

---

## Architecture

### Data Flow

```
HOME ASSISTANT AUTOMATIONS
        ↓
   MQTT BROKER
        ↓
  ┌─────┴─────┐
  ↓           ↓
MQTT Topics   INFLUXDB
  ↓           ↓
DASHBOARD   ANALYTICS
```

### Storage Tiers

**Tier 1: In-Memory (Home Assistant)**
- Last 50 events
- Real-time display on dashboard
- Fast access, limited history
- Clears on restart

**Tier 2: Time-Series Database (InfluxDB)**
- All events with timestamps
- 30-day default retention
- Metric-based queries
- Persistent across restarts

**Tier 3: Archive (Optional)**
- Long-term storage (90+ days)
- Compressed historical data
- Annual trend analysis
- Compliance/audit trail

---

## InfluxDB Configuration

### Installation & Setup

**Home Assistant InfluxDB Integration**:
```yaml
# configuration.yaml
influxdb:
  host: localhost              # or IP of InfluxDB server
  port: 8086                   # Default InfluxDB port
  database: office_heating     # Database name
  username: homeassistant      # InfluxDB user
  password: HA_PASSWORD        # InfluxDB password
  max_retries: 3
  default_measurement: state
  precision: s
  verify_ssl: true

  # Include specific entities (whitelist approach)
  include:
    entities:
      - sensor.presence_sensor_office01_temperature
      - binary_sensor.presence_sensor_office01_presence
      - binary_sensor.door_sensor_office01
      - sensor.gw2000a_temperature
      - climate.moes_thermostat_office01
      - sensor.office_current_temperature
      - sensor.office_target_temperature
```

### Database Design

**InfluxDB Organization**:
```
Database: office_heating

Measurements:
├── heating_events           (Event logs)
├── sensor_data             (Sensor readings)
├── forecast_data           (Weather forecasts)
├── performance_metrics     (System metrics)
└── system_health           (Health checks)
```

---

## Event Logging Tables

### 1. HEATING_EVENTS Measurement

**Purpose**: Log all significant heating automation events

**Schema**:
```
Measurement: heating_events
Tags (indexed for fast queries):
  event_type: "heating_started" | "heating_stopped" | "door_opened" | etc.
  severity: "info" | "warning" | "error" | "critical"
  room_mode: "door_closed" | "door_open" | "away" | "override"

Fields (stored values):
  timestamp: ISO 8601
  title: string
  description: string
  room_temperature: float (°C)
  target_temperature: float (°C)
  outdoor_temperature: float (°C)
  heating_intensity: integer (0-100%)
  door_open: boolean
  presence_detected: boolean
  notification_sent: boolean
  user_responded: boolean
  response_time_sec: integer
  yeti_active: boolean
  forecast_trend: string ("warming" | "cooling" | "stable")
  event_duration_sec: integer

Timestamp: nanosecond precision
```

**Example Entry**:
```json
{
  "measurement": "heating_events",
  "tags": {
    "event_type": "heating_started",
    "severity": "info",
    "room_mode": "door_closed"
  },
  "fields": {
    "room_temperature": 18.2,
    "target_temperature": 21.0,
    "outdoor_temperature": 8.5,
    "heating_intensity": 75,
    "door_open": false,
    "presence_detected": true,
    "notification_sent": false,
    "yeti_active": false
  },
  "timestamp": 1698508500000000000
}
```

---

### 2. SENSOR_DATA Measurement

**Purpose**: Store continuous sensor readings for historical analysis

**Schema**:
```
Measurement: sensor_data
Tags:
  sensor_type: "temperature" | "presence" | "door" | "outdoor"
  sensor_name: "room" | "outdoor" | "office_presence" | "office_door"
  location: "office" | "hallway" | "outdoor"

Fields:
  value: float or boolean
  unit: string ("°C", "%", "lx", etc.)
  raw_value: integer
  status: string ("online" | "offline" | "error")
  update_count: integer
  last_update_age_sec: integer

Timestamp: Every reading or every 30 seconds (configurable)
```

**Example Entries**:
```json
[
  {
    "measurement": "sensor_data",
    "tags": {
      "sensor_type": "temperature",
      "sensor_name": "room",
      "location": "office"
    },
    "fields": {
      "value": 19.5,
      "unit": "°C",
      "status": "online",
      "update_count": 1234
    },
    "timestamp": 1698508530000000000
  },
  {
    "measurement": "sensor_data",
    "tags": {
      "sensor_type": "presence",
      "sensor_name": "office_presence",
      "location": "office"
    },
    "fields": {
      "value": true,
      "status": "online"
    },
    "timestamp": 1698508530000000000
  }
]
```

---

### 3. FORECAST_DATA Measurement

**Purpose**: Store weather forecast data and trends for analysis

**Schema**:
```
Measurement: forecast_data
Tags:
  forecast_source: "metno" | "gw2000a"
  forecast_hours_ahead: integer (0, 1, 2, 6, 12, 24, 48)
  location: "office" | "nearby"

Fields:
  temperature: float (°C)
  humidity: float (%)
  wind_speed: float (m/s)
  precipitation_probability: float (%)
  condition: string ("sunny" | "cloudy" | "rainy" | "snow" | etc.)
  trend: string ("warming" | "cooling" | "stable")
  temperature_change_2h: float (°C)
  temperature_change_6h: float (°C)

Timestamp: Hourly forecast update times
```

**Example Entries**:
```json
[
  {
    "measurement": "forecast_data",
    "tags": {
      "forecast_source": "metno",
      "forecast_hours_ahead": 0,
      "location": "office"
    },
    "fields": {
      "temperature": 8.5,
      "humidity": 65.0,
      "wind_speed": 4.2,
      "precipitation_probability": 10.0,
      "condition": "partly_cloudy",
      "trend": "cooling"
    },
    "timestamp": 1698508500000000000
  },
  {
    "measurement": "forecast_data",
    "tags": {
      "forecast_source": "metno",
      "forecast_hours_ahead": 6,
      "location": "office"
    },
    "fields": {
      "temperature": 5.2,
      "humidity": 70.0,
      "wind_speed": 5.1,
      "precipitation_probability": 20.0,
      "condition": "cloudy",
      "trend": "cooling"
    },
    "timestamp": 1698508500000000000
  }
]
```

---

### 4. PERFORMANCE_METRICS Measurement

**Purpose**: Track system performance and efficiency

**Schema**:
```
Measurement: performance_metrics
Tags:
  metric_type: "response_time" | "efficiency" | "comfort" | "health"
  component: "heating" | "notification" | "forecast" | "logging" | "mqtt"
  status: "ok" | "warning" | "error"

Fields:
  value: float
  unit: string ("sec", "%", "°C", etc.)
  min_expected: float
  max_expected: float
  within_spec: boolean
  timestamp_ms: integer

Timestamp: Per measurement or per minute
```

**Metric Types**:
1. **Response Times**:
   - Heating activation: 0-10 seconds
   - Notification send: 0-30 seconds
   - MQTT publish: 0-5 seconds
   - Dashboard update: 0-2 seconds

2. **Efficiency**:
   - Heating efficiency: Time from presence to target
   - Energy usage per degree: (intensity * duration) / (target - current)
   - Forecast accuracy: Predicted vs actual
   - Notification effectiveness: Response rate %

3. **Comfort**:
   - Temperature overshoot: Max - Target
   - Settling time: Time to stabilize
   - Variance from target: Std deviation
   - Presence satisfaction: User override rate

---

## Automations for Data Logging

### Automation 1: Event Logger

```yaml
- id: office_heating_event_logger
  alias: Office Heating - Event Logger
  description: Log all heating events to InfluxDB
  triggers:
    - platform: state
      entity_id:
        - climate.moes_thermostat_office01
        - binary_sensor.presence_sensor_office01_presence
        - binary_sensor.door_sensor_office01
      to: ~  # Any state change
  condition:
    - condition: template
      value_template: "{{ trigger.from_state != trigger.to_state }}"
  action:
    - service: influxdb.write
      data_template:
        measurement: "heating_events"
        tags:
          event_type: "{{ trigger.entity_id.split('.')[-1] }}"
          severity: "info"
          room_mode: "{{ states('input_select.office_room_mode') }}"
        fields:
          title: "State Change"
          room_temperature: "{{ states('sensor.presence_sensor_office01_temperature') | float(18) }}"
          target_temperature: "{{ states('input_number.office_target_temperature') | float(21) }}"
          outdoor_temperature: "{{ states('sensor.gw2000a_temperature') | float(10) }}"
          heating_intensity: "{{ states('sensor.office_climate_intensity') | int(50) }}"
          door_open: "{{ states('binary_sensor.door_sensor_office01') == 'on' }}"
          presence_detected: "{{ states('binary_sensor.presence_sensor_office01_presence') == 'on' }}"
```

### Automation 2: Sensor Data Logger

```yaml
- id: office_heating_sensor_logger
  alias: Office Heating - Sensor Data Logger
  description: Log sensor data every 5 minutes
  triggers:
    - platform: time_pattern
      minutes: '/5'  # Every 5 minutes
  condition:
    - condition: state
      entity_id: input_boolean.office_heating_enabled
      state: 'on'
  action:
    - service: influxdb.write
      data:
        measurement: "sensor_data"
        tags:
          sensor_type: "temperature"
          sensor_name: "room"
          location: "office"
        fields:
          value: "{{ states('sensor.presence_sensor_office01_temperature') | float(18) }}"
          unit: "°C"
          status: "online"
          update_count: "{{ state_attr('sensor.presence_sensor_office01_temperature', 'update_count') | int(0) }}"
    - service: influxdb.write
      data:
        measurement: "sensor_data"
        tags:
          sensor_type: "temperature"
          sensor_name: "outdoor"
          location: "office"
        fields:
          value: "{{ states('sensor.gw2000a_temperature') | float(10) }}"
          unit: "°C"
          status: "online"
    - service: influxdb.write
      data:
        measurement: "sensor_data"
        tags:
          sensor_type: "presence"
          sensor_name: "office_presence"
          location: "office"
        fields:
          value: "{{ states('binary_sensor.presence_sensor_office01_presence') == 'on' }}"
          status: "online"
    - service: influxdb.write
      data:
        measurement: "sensor_data"
        tags:
          sensor_type: "door"
          sensor_name: "office_door"
          location: "office"
        fields:
          value: "{{ states('binary_sensor.door_sensor_office01') == 'on' }}"
          status: "online"
```

### Automation 3: Forecast Data Logger

```yaml
- id: office_heating_forecast_logger
  alias: Office Heating - Forecast Data Logger
  description: Log weather forecast data hourly
  triggers:
    - platform: time_pattern
      hours: '*'  # Every hour
  action:
    # Current forecast (0 hours ahead)
    - service: influxdb.write
      data:
        measurement: "forecast_data"
        tags:
          forecast_source: "metno"
          forecast_hours_ahead: 0
          location: "office"
        fields:
          temperature: "{{ state_attr('weather.met_office', 'temperature') | float(10) }}"
          humidity: "{{ state_attr('weather.met_office', 'humidity') | float(50) }}"
          wind_speed: "{{ state_attr('weather.met_office', 'wind_speed') | float(0) }}"
          condition: "{{ states('weather.met_office') }}"
          trend: "{{ states('sensor.office_forecast_trend') }}"

    # 6-hour forecast
    - service: influxdb.write
      data_template:
        measurement: "forecast_data"
        tags:
          forecast_source: "metno"
          forecast_hours_ahead: 6
          location: "office"
        fields:
          temperature: >
            {%- set forecast = state_attr('weather.met_office', 'forecast') -%}
            {%- if forecast and forecast[6] %} {{ forecast[6].temperature | float(10) }} {% else %} 10 {% endif %}
          humidity: >
            {%- set forecast = state_attr('weather.met_office', 'forecast') -%}
            {%- if forecast and forecast[6] %} {{ forecast[6].humidity | float(50) }} {% else %} 50 {% endif %}
          trend: "{{ states('sensor.office_forecast_trend_6h') }}"
```

### Automation 4: Performance Metrics Logger

```yaml
- id: office_heating_performance_logger
  alias: Office Heating - Performance Metrics Logger
  description: Log performance metrics every 10 minutes
  triggers:
    - platform: time_pattern
      minutes: '/10'
  action:
    - service: influxdb.write
      data_template:
        measurement: "performance_metrics"
        tags:
          metric_type: "efficiency"
          component: "heating"
          status: "ok"
        fields:
          value: >
            {%- set current = states('sensor.presence_sensor_office01_temperature') | float(20) -%}
            {%- set target = states('input_number.office_target_temperature') | float(21) -%}
            {%- if current < target %} {{ ((target - current) * 10) | int }} {% else %} 0 {% endif %}
          unit: "seconds_to_target"
          within_spec: "{{ (states('sensor.presence_sensor_office01_temperature') | float(20) - states('input_number.office_target_temperature') | float(21)) | abs < 1.0 }}"
```

---

## InfluxQL Queries for Analysis

### Query 1: Events Over Time

```sql
SELECT * FROM heating_events
WHERE time > now() - 7d
  AND event_type = 'heating_started'
ORDER BY time DESC
```

**Use Case**: View all heating start events over last 7 days

---

### Query 2: Temperature Trends

```sql
SELECT MEAN(room_temperature) as avg_room,
       MEAN(target_temperature) as avg_target,
       MEAN(outdoor_temperature) as avg_outdoor
FROM sensor_data
WHERE time > now() - 24h
GROUP BY time(1h)
```

**Use Case**: Hourly average temperatures to identify patterns

---

### Query 3: Heating Efficiency

```sql
SELECT
  COUNT(heating_intensity) as events,
  MEAN(heating_intensity) as avg_intensity,
  MAX(room_temperature) as max_temp,
  MEAN(room_temperature) as avg_temp
FROM heating_events
WHERE time > now() - 7d
  AND event_type = 'heating_started'
GROUP BY time(1d)
```

**Use Case**: Daily heating efficiency metrics

---

### Query 4: Forecast Accuracy

```sql
SELECT
  forecast_data.temperature as forecasted,
  sensor_data.value as actual,
  (forecast_data.temperature - sensor_data.value) as error
FROM forecast_data, sensor_data
WHERE forecast_data.forecast_hours_ahead = 6
  AND sensor_data.sensor_type = 'temperature'
  AND time > now() - 7d
```

**Use Case**: Validate forecast accuracy for trend analysis

---

### Query 5: Notification Response Times

```sql
SELECT
  COUNT(*) as notification_count,
  MEAN(response_time_sec) as avg_response,
  MAX(response_time_sec) as max_response,
  PERCENTILE(response_time_sec, 95) as p95_response
FROM heating_events
WHERE notification_sent = true
  AND user_responded = true
  AND time > now() - 30d
```

**Use Case**: Track user response patterns to notifications

---

## Dashboard Graphs

### Graph 1: Temperature Over Time

**InfluxQL**:
```sql
SELECT MEAN(room_temperature), MEAN(target_temperature)
FROM sensor_data
WHERE time > now() - 24h
GROUP BY time(5m)
```

**Display**: Line chart with two series
- Current temperature (blue)
- Target temperature (red)

---

### Graph 2: Heating Intensity vs Temperature

**InfluxQL**:
```sql
SELECT heating_intensity, room_temperature
FROM heating_events
WHERE time > now() - 7d
GROUP BY time(1h)
```

**Display**: Scatter plot showing relationship

---

### Graph 3: Forecast vs Actual

**InfluxQL**:
```sql
SELECT forecast_data.temperature, sensor_data.value
FROM forecast_data, sensor_data
WHERE forecast_data.forecast_hours_ahead = 0
```

**Display**: Line chart comparing forecast to actual

---

### Graph 4: Event Distribution

**InfluxQL**:
```sql
SELECT COUNT(*) FROM heating_events
WHERE time > now() - 7d
GROUP BY event_type, time(1d)
```

**Display**: Stacked bar chart by event type

---

## Data Retention Policy

### Default Configuration

```
InfluxDB Retention Policies:
├── autogen (default)
│   └─ Duration: 30 days
│   └─ Replication: 1
│
├── archive
│   └─ Duration: 90 days
│   └─ Replication: 1
│
└── longterm
    └─ Duration: 365 days (1 year)
    └─ Replication: 1
```

### Cleanup Automation

```yaml
- id: office_heating_data_cleanup
  alias: Office Heating - InfluxDB Cleanup
  description: Archive old events to longterm storage
  triggers:
    - platform: time
      at: "03:00:00"  # 3 AM daily
  condition:
    - condition: template
      value_template: "{{ now().day == 1 }}"  # First of month
  action:
    - service: influxdb.write
      data_template:
        measurement: "archive_marker"
        fields:
          archived_rows: "{{ rows_from_previous_month }}"
          timestamp_ms: "{{ now().timestamp() * 1000 | int }}"
```

---

## Data Export & Backup

### CSV Export (via Home Assistant)

```yaml
- id: office_heating_export_csv
  alias: Office Heating - Export CSV
  triggers:
    - platform: time
      at: "04:00:00"  # 4 AM daily
  action:
    - service: python_script.export_influxdb_csv
      data:
        database: office_heating
        measurement: heating_events
        output_file: /config/exports/office_heating_events_{{ now().strftime('%Y-%m-%d') }}.csv
```

### Backup to Remote Storage

```yaml
- id: office_heating_backup
  alias: Office Heating - Backup InfluxDB
  triggers:
    - platform: time
      at: "05:00:00"  # 5 AM daily
  action:
    - service: shell_command.backup_influxdb
      data:
        timestamp: "{{ now().strftime('%Y-%m-%d_%H-%M-%S') }}"
```

---

## Integration with Dashboard

### Dashboard Card: Event Log with InfluxDB

```yaml
# Lovelace dashboard
type: custom:history-stat-card
entity: sensor.office_heating_events
title: "Office Heating Events (Last 7 Days)"
stat_period: 7d

# Or custom graph card:
type: custom:plotly-graph
refresh_interval: 60
data_sources:
  - entity: sensor.office_heating_events
    name: "Heating Events"
  - entity: sensor.office_sensor_data
    name: "Sensor Data"
  - entity: sensor.office_forecast_data
    name: "Forecast Data"
```

---

## Data Quality Checks

### Validation Rules

```yaml
Heating Events:
  ✅ Timestamp must be valid ISO 8601
  ✅ Room temperature: -10°C to +50°C
  ✅ Target temperature: 15°C to 30°C
  ✅ Heating intensity: 0-100%
  ✅ Event type must be from predefined list

Sensor Data:
  ✅ Update interval: Max 5 minutes between readings
  ✅ Status: "online", "offline", or "error"
  ✅ Temperature variance: Max 1°C per 30 seconds
  ✅ Presence: Boolean (true/false)

Forecast Data:
  ✅ Timestamp: Must be within forecast period
  ✅ Temperature: -20°C to +50°C
  ✅ Humidity: 0-100%
  ✅ Wind speed: 0-50 m/s
  ✅ Precipitation: 0-100%

Performance Metrics:
  ✅ Response time: 0-300 seconds
  ✅ Value ranges defined per metric
  ✅ Status: "ok", "warning", "error"
```

### Data Quality Automation

```yaml
- id: office_heating_data_quality_check
  alias: Office Heating - Data Quality Check
  triggers:
    - platform: time_pattern
      minutes: '/30'
  action:
    # Check for missing sensor data
    - service: logbook.log
      data_template:
        name: "Data Quality Alert"
        message: >
          {% if (now() - as_datetime(states.sensor.presence_sensor_office01_temperature.last_updated)).total_seconds() > 300 %}
          Temperature sensor stale (>5 min)
          {% endif %}
```

---

## Performance Optimization

### InfluxDB Tuning

```
Configuration:
  max-series-per-database: 1000000
  max-values-per-tag: 100000
  cache-max-memory-bytes: 536870912  # 512 MB

Index:
  index-version: "tsi1"  # Time Series Index

Retention:
  compact: true
  check-interval: "10m"
```

### Query Optimization

```
Guidelines:
  ✅ Use tags for indexing (event_type, sensor_name)
  ✅ Use fields for values (temperature, intensity)
  ✅ Limit queries to necessary time range
  ✅ Use GROUP BY time() for aggregation
  ✅ Downsample old data
```

---

## Troubleshooting

### Common Issues

**Issue**: Data not appearing in InfluxDB
- Check InfluxDB service is running
- Verify Home Assistant InfluxDB integration enabled
- Check credentials in configuration.yaml
- Review logs: `home-assistant.log`

**Issue**: Query returns no data
- Verify measurement name is correct
- Check timestamp range (use `now() - 7d`)
- Confirm tags are properly indexed
- Check data exists with: `SHOW MEASUREMENTS`

**Issue**: High memory usage
- Reduce sampling frequency (increase time interval)
- Enable retention policies to clean old data
- Downsample high-frequency measurements
- Archive data to external storage

---

## Summary

| Feature | Before (In-Memory) | After (InfluxDB) |
|---------|-------------------|------------------|
| Storage | 50 events | 30+ days |
| Retention | Until restart | Persistent |
| Query Speed | Linear | Indexed |
| Analytics | Limited | Full TS analysis |
| Backup | Manual | Automated |
| Scalability | Limited | Excellent |
| Cost | Zero | ~Storage |

---

**InfluxDB Event Logging Status**: ✅ Designed & Ready for Implementation

