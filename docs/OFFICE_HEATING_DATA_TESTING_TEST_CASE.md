# Office Heating Automation - Comprehensive Data Testing Test Case

**Test Case ID**: TC-DATA-001 (Comprehensive Data Testing)
**Version**: 1.0
**Created**: 2025-10-28
**Priority**: HIGH
**Type**: Integration + Data Validation

---

## Executive Summary

This comprehensive test case validates the complete data lifecycle:
- **Data Collection**: Sensors capturing data correctly
- **Data Storage**: Events and measurements stored in InfluxDB
- **Data Quality**: Validation rules enforced
- **Data Retrieval**: Queries returning correct results
- **Data Analysis**: Trends and analytics calculated properly

**Scope**: 24-hour data collection cycle with 100+ data points across 4 measurement types

---

## Test Objectives

1. ✅ Verify data is collected from all sensors
2. ✅ Validate data is stored in InfluxDB correctly
3. ✅ Confirm data quality validation works
4. ✅ Test data retrieval and query performance
5. ✅ Validate analytics calculations
6. ✅ Verify data integrity across time periods
7. ✅ Test data export and backup
8. ✅ Confirm dashboard displays data correctly

---

## Test Environment Requirements

### Software
- Home Assistant 2025.x.x+
- InfluxDB 2.x or 1.8.x
- Home Assistant InfluxDB Integration
- Test database: `office_heating_test`

### Hardware
- Adequate disk space: 1 GB minimum
- Memory: 512 MB InfluxDB
- Network: Reliable MQTT connection

### Configuration
- InfluxDB enabled and accessible
- MQTT broker operational
- All sensors paired and responding
- Test data fixtures prepared

---

## Test Data Set

### 1. Temperature Data (24-hour cycle)

```
Time     Room Temp   Target Temp   Outdoor Temp   Heating %
──────────────────────────────────────────────────────────
08:00    16°C       21°C          5°C            0%
09:00    17°C       21°C          6°C            70%
10:00    18°C       21°C          7°C            60%
11:00    19°C       21°C          8°C            50%
12:00    20°C       21°C          10°C           30%
13:00    21°C       21°C          12°C           5%
14:00    21°C       21°C          14°C           0%
15:00    21°C       21°C          12°C           0%
16:00    20.5°C     21°C          8°C            20%
17:00    20°C       21°C          5°C            40%
18:00    19°C       21°C          4°C            60%
23:00    18°C       18°C (away)   3°C            10%
```

### 2. Event Types (Expected Events)

```
Heating Started:        T=08:30 (presence + cold)
Heating Stopped:        T=13:00 (target reached)
Door Opened:            T=14:15 (10 min open)
Door Closed:            T=14:20 (user action)
Forecast Updated:       T=09:00, 10:00, ..., 23:00 (hourly)
Away Mode Activated:    T=18:30 (no presence 15+ min)
Notification Sent:      T=14:25 (close door alert)
User Responded:         T=14:27 (user closed door)
```

### 3. Sensor Data Points

```
Temperature:            Every 30 seconds (2,880 readings/24h)
Presence:               State changes (5-10 readings/24h)
Door:                   State changes (3-5 readings/24h)
Outdoor Temp:           Every 5 minutes (288 readings/24h)
```

### 4. Forecast Data

```
Current forecast:       Hourly (24 readings)
6-hour forecast:        Hourly (24 readings)
24-hour forecast:       Hourly (24 readings)
Trends:                 Warming, Cooling, Stable (varies)
```

---

## Test Execution Timeline

### Phase 1: Data Collection (24 hours)

**Day 1 - Morning (08:00-12:00)**

**Objective**: Collect heating startup and ramp-up data

**Test Steps**:
1. Start test at 08:00
2. Simulate presence detection at 08:00
3. Monitor temperature rise from 16°C to 20°C
4. Record all events and sensor readings
5. Verify InfluxDB receives all data

**Expected Results**:
- Heating starts within 10 minutes (08:10)
- Temperature increases ~0.25°C per 15 minutes
- 50+ temperature readings collected
- 5+ heating events logged
- All data appears in InfluxDB within 5 seconds

**Validation**:
```sql
SELECT COUNT(*) FROM sensor_data
WHERE sensor_type = 'temperature'
  AND time > '2025-10-28T08:00:00Z'
  AND time < '2025-10-28T12:00:00Z'
```
Expected: 480+ readings (every 30 sec)

---

**Day 1 - Afternoon (12:00-17:00)**

**Objective**: Collect steady-state and transition data

**Test Steps**:
1. Verify heating stops when target reached (13:00)
2. Maintain temperature at 21°C ±0.5°C
3. Simulate door opening at 14:15
4. Verify door close notification sent
5. Monitor forecast updates (hourly)
6. Record all transitions

**Expected Results**:
- Heating intensity drops to 0% by 13:00
- Temperature stable 20.5°C - 21.5°C
- Door event triggers YETI activation
- Close door alert sent at 14:25
- 1 user response (door closed) at 14:27
- 5 forecast updates collected

**Validation**:
```sql
SELECT heating_intensity FROM heating_events
WHERE time > '2025-10-28T13:00:00Z'
  AND time < '2025-10-28T14:00:00Z'
```
Expected: intensity ≈ 0-5%

---

**Day 1 - Evening (17:00-23:00)**

**Objective**: Collect absence detection and away mode data

**Test Steps**:
1. Simulate presence loss at 18:15
2. Verify away mode activates at 18:30 (15 min timeout)
3. Monitor temperature reduction to 18°C
4. Monitor heating reduction to minimal
5. Verify no YETI activation
6. Record all evening events

**Expected Results**:
- Away mode activates at 18:30
- Target temperature changes to 18°C
- Heating intensity drops to 10-20%
- Room temperature drifts to 18.5°C
- 4+ away mode events logged

**Validation**:
```sql
SELECT * FROM heating_events
WHERE event_type = 'away_mode_activated'
  AND time > '2025-10-28T18:00:00Z'
  AND time < '2025-10-28T23:00:00Z'
```
Expected: 1 event at ~18:30

---

### Phase 2: Data Validation (2 hours)

**Objective**: Verify data quality and completeness

**Test Case 1: Missing Data Detection**

```yaml
Test Steps:
  1. Query data count by hour
  2. Verify no gaps >5 minutes
  3. Check for offline sensor periods
  4. Validate timestamp continuity

Expected Results:
  ✅ No gaps >5 minutes
  ✅ All sensors reporting
  ✅ Timestamps sequential
  ✅ No duplicate readings
```

**InfluxQL Query**:
```sql
SELECT COUNT(*) FROM sensor_data
GROUP BY time(1h)
```

Expected Output:
```
time          count
──────────────────
08:00-09:00   120
09:00-10:00   120
10:00-11:00   120
... (no gaps)
23:00-00:00   120
```

---

**Test Case 2: Data Type Validation**

```yaml
Fields to Validate:
  ✅ room_temperature: Float, range -10 to +50°C
  ✅ target_temperature: Float, range 15 to 30°C
  ✅ heating_intensity: Integer, range 0-100%
  ✅ door_open: Boolean (true/false)
  ✅ presence_detected: Boolean (true/false)
  ✅ timestamp: Valid ISO 8601
```

**Validation Query**:
```sql
SELECT * FROM heating_events
WHERE room_temperature < -10
   OR room_temperature > 50
   OR target_temperature < 15
   OR target_temperature > 30
   OR heating_intensity < 0
   OR heating_intensity > 100
```

Expected Result: **0 rows** (no invalid data)

---

**Test Case 3: Temperature Consistency**

```yaml
Validation Rules:
  ✅ Room temp increases when heating active
  ✅ Room temp decreases when heating off
  ✅ No jumps >1°C in 30 seconds
  ✅ Follows expected curve during heating
```

**Validation**:
```sql
SELECT
  LAG(value) OVER (ORDER BY time) as prev_temp,
  value as curr_temp,
  (value - LAG(value) OVER (ORDER BY time)) as delta
FROM sensor_data
WHERE sensor_type = 'temperature'
  AND sensor_name = 'room'
ORDER BY time
```

Expected: All deltas between -0.5°C and +0.5°C

---

**Test Case 4: Event Correlation**

```yaml
Expected Patterns:
  ✅ Heating starts → temperature rises
  ✅ Door opens → YETI activates
  ✅ Door opens 10+ min → notification sent
  ✅ Presence loss 15+ min → away mode
  ✅ Temperature reaches target → heating stops
```

**Validation Query**:
```sql
SELECT
  (SELECT COUNT(*) FROM heating_events
   WHERE event_type = 'heating_started') as heating_starts,
  (SELECT COUNT(*) FROM sensor_data
   WHERE sensor_type = 'temperature'
   AND value > 17) as warm_readings
```

Expected: heating_starts ≥ 1 AND warm_readings > 100

---

### Phase 3: Query Performance (1 hour)

**Objective**: Validate query performance and response times

**Test Case 1: Simple Range Query**

```sql
SELECT * FROM heating_events
WHERE time > now() - 24h
  AND event_type = 'heating_started'
```

**Expected Performance**:
- Response time: <1 second
- Rows returned: 1-3
- Index used: event_type tag

---

**Test Case 2: Aggregation Query**

```sql
SELECT MEAN(room_temperature), MEAN(heating_intensity)
FROM heating_events
WHERE time > now() - 24h
GROUP BY time(1h)
```

**Expected Performance**:
- Response time: <2 seconds
- Groups returned: 16-24 (hourly)
- Memory usage: <50 MB

---

**Test Case 3: JOIN Query (InfluxDB 1.8)**

```sql
SELECT
  forecast_data.temperature as forecast,
  sensor_data.value as actual
FROM forecast_data, sensor_data
WHERE forecast_data.forecast_hours_ahead = 6
  AND sensor_data.sensor_type = 'temperature'
  AND time > now() - 24h
LIMIT 100
```

**Expected Performance**:
- Response time: <3 seconds
- Rows returned: 20-30
- Accuracy of forecast: ±3°C

---

**Test Case 4: Complex Aggregation**

```sql
SELECT
  COUNT(*) as event_count,
  MEAN(room_temperature) as avg_temp,
  STDDEV(room_temperature) as temp_variance,
  MAX(heating_intensity) as peak_intensity,
  PERCENTILE(response_time_sec, 95) as p95_response
FROM heating_events
WHERE time > now() - 24h
```

**Expected Performance**:
- Response time: <2 seconds
- Accurate calculations
- All statistics computed

---

### Phase 4: Analytics Verification (1 hour)

**Objective**: Validate calculated metrics and trends

**Test Case 1: Temperature Trend Analysis**

```yaml
Expected Trends:
  08:00-13:00: WARMING (rising temperature)
  13:00-18:00: STABLE (constant ~21°C)
  18:00-23:00: COOLING (slight decline)
```

**Validation Query**:
```sql
SELECT
  DERIVATIVE(MEAN(room_temperature), 1h) as trend
FROM sensor_data
WHERE sensor_type = 'temperature'
  AND time > now() - 24h
GROUP BY time(2h)
```

Expected:
```
time          trend
──────────────────
08:00-10:00   +0.25°C/h (warming)
10:00-13:00   +0.15°C/h (warming)
13:00-18:00   ~0°C/h (stable)
18:00-23:00   -0.2°C/h (cooling)
```

---

**Test Case 2: Heating Efficiency Metrics**

```yaml
Calculations:
  Time to Target: From heating_started to target_reached
  Average Intensity: Mean of heating_intensity during heating
  Overshoot: MAX(room_temp) - target_temp
  Settling Time: Time for temp to stabilize ±0.5°C
```

**Validation**:
```sql
SELECT
  COUNT(*) as heating_cycles,
  MEAN(heating_intensity) as avg_intensity,
  MAX(room_temperature) - 21.0 as max_overshoot,
  (SUM(heating_intensity) * 5 / 1000) as estimated_energy_use
FROM heating_events
WHERE event_type IN ('heating_started', 'heating_stopped')
  AND time > now() - 24h
```

Expected Results:
- Heating cycles: 2-4
- Avg intensity: 40-60%
- Max overshoot: 0-0.5°C
- Energy: Reasonable estimate

---

**Test Case 3: Notification Effectiveness**

```yaml
Metrics:
  Notifications Sent: Total count
  User Responses: Count of action button clicks
  Response Rate: % who responded
  Avg Response Time: Mean time to respond
  Dismissal Rate: % who ignored
```

**Validation Query**:
```sql
SELECT
  COUNT(*) as notifications_sent,
  COUNT_DISTINCT(user_responded=true) as user_responses,
  (COUNT(user_responded) / COUNT(*)) * 100 as response_rate,
  MEAN(response_time_sec) as avg_response_time
FROM heating_events
WHERE notification_sent = true
  AND time > now() - 24h
```

Expected Results:
- Notifications: 2-5
- Response rate: 80-100%
- Avg response time: <5 minutes

---

**Test Case 4: Forecast Accuracy**

```yaml
Accuracy Metrics:
  MAE (Mean Absolute Error): Avg difference between forecast and actual
  RMSE (Root Mean Squared Error): Magnitude of errors
  Bias: Systematic over/under prediction
  Hit Rate: % within ±1°C
```

**Validation Query**:
```sql
SELECT
  AVG(ABS(forecast - actual)) as mae,
  AVG(forecast - actual) as bias,
  SUM(CASE WHEN ABS(forecast - actual) <= 1 THEN 1 ELSE 0 END) / COUNT(*) * 100 as hit_rate
FROM (
  SELECT
    f.temperature as forecast,
    s.value as actual
  FROM forecast_data f
  JOIN sensor_data s
  WHERE f.forecast_hours_ahead = 6
    AND s.sensor_type = 'temperature'
    AND f.time > now() - 24h
)
```

Expected Results:
- MAE: <2°C
- Bias: <0.5°C (no systematic error)
- Hit rate: >70%

---

### Phase 5: Data Export & Backup (30 minutes)

**Objective**: Verify data can be exported and backed up

**Test Case 1: CSV Export**

```yaml
Steps:
  1. Run export automation
  2. Verify CSV file created
  3. Check file size (expect ~100-200 KB)
  4. Validate CSV format
  5. Spot-check data samples
  6. Verify all rows present

Expected Output:
  File: office_heating_events_2025-10-28.csv
  Size: 100-300 KB
  Rows: 500-1000
  Format: timestamp, event_type, room_temp, target_temp, ...
```

**Validation**:
```bash
# Check file exists
ls -lh office_heating_events_2025-10-28.csv

# Count rows
wc -l office_heating_events_2025-10-28.csv

# Verify format
head -5 office_heating_events_2025-10-28.csv
```

---

**Test Case 2: Database Backup**

```yaml
Steps:
  1. Create backup via automation
  2. Verify backup file created
  3. Check timestamp
  4. Verify backup size reasonable
  5. Test restore procedure
  6. Verify restored data matches original

Expected Output:
  Backup: office_heating_backup_2025-10-28_04-00-00.sql
  Size: 200-500 KB
  Verified: Can restore successfully
```

---

**Test Case 3: Data Integrity After Restore**

```sql
-- Before backup
SELECT COUNT(*) as original_count FROM heating_events

-- After restore
SELECT COUNT(*) as restored_count FROM heating_events

-- Verify match
SELECT
  CASE WHEN original_count = restored_count THEN 'PASS'
       ELSE 'FAIL' END as integrity_check
```

Expected: Both counts match (data integrity verified)

---

### Phase 6: Dashboard Integration (30 minutes)

**Objective**: Verify dashboard displays data correctly

**Test Case 1: Event Log Card**

```yaml
Verification:
  ✅ Shows last 10 events
  ✅ Displays timestamp for each
  ✅ Shows event type icon
  ✅ Displays event title
  ✅ Auto-refreshes every 60 seconds
  ✅ No errors in console
```

---

**Test Case 2: Temperature Graph**

```yaml
Verification:
  ✅ Shows 24-hour temperature curve
  ✅ X-axis: Time (hourly markers)
  ✅ Y-axis: Temperature (15-25°C range)
  ✅ Blue line: Current temperature
  ✅ Red line: Target temperature
  ✅ Smooth curves (no gaps)
  ✅ Updates every 5 minutes
```

---

**Test Case 3: Heating Intensity Chart**

```yaml
Verification:
  ✅ Shows intensity over time
  ✅ Bars colored green (0-30%), yellow (30-70%), red (70-100%)
  ✅ Correlates with temperature rise
  ✅ Shows zero intensity when target reached
  ✅ Responsive to door/presence changes
```

---

**Test Case 4: Forecast Comparison**

```yaml
Verification:
  ✅ Shows forecast vs actual temperature
  ✅ Forecast line (light gray)
  ✅ Actual line (blue)
  ✅ ±2°C error band shown
  ✅ Legend explains both lines
  ✅ Updates hourly
```

---

### Phase 7: Performance & Stress (1 hour)

**Objective**: Verify system handles high data volume

**Test Case 1: High Frequency Data (Stress Test)**

```yaml
Scenario: Increase sensor update frequency
  - Normal: Every 30 seconds
  - Stress: Every 5 seconds
  - Duration: 1 hour
  - Total readings: 720 (vs normal 120)

Expected Results:
  ✅ InfluxDB handles high write rate
  ✅ No data loss
  ✅ Query performance acceptable
  ✅ No dashboard lag
  ✅ Memory usage reasonable
```

---

**Test Case 2: Large Query Load**

```yaml
Scenario: Run complex queries simultaneously
  - 5 concurrent queries
  - Each: 24-hour aggregate
  - Run for 30 minutes
  - Monitor CPU and memory

Expected Results:
  ✅ All queries complete
  ✅ Response times <5 seconds
  ✅ CPU usage <50%
  ✅ Memory usage <1 GB
  ✅ No errors or timeouts
```

---

**Test Case 3: Database Size Growth**

```yaml
Scenario: Monitor storage growth over 24 hours

Expected:
  - Event data: ~5-10 MB
  - Sensor data: ~20-50 MB (depending on frequency)
  - Forecast data: ~1-2 MB
  - Total: ~30-60 MB/day

  Annual projection: ~11-22 GB/year
  Storage cost: Minimal (well within typical InfluxDB quotas)
```

---

## Expected Results Summary

### Data Collection (Phase 1)
| Metric | Expected | Pass/Fail |
|--------|----------|-----------|
| Temperature readings | 2,880 | ☐ |
| Heating events | 5-10 | ☐ |
| Forecast updates | 24 | ☐ |
| Total data points | 3,000+ | ☐ |
| InfluxDB write success | 100% | ☐ |

---

### Data Quality (Phase 2)
| Check | Expected | Pass/Fail |
|-------|----------|-----------|
| Missing data gaps | None (>5 min) | ☐ |
| Invalid values | 0 rows | ☐ |
| Duplicate readings | 0 rows | ☐ |
| Timestamp continuity | Unbroken | ☐ |
| Event correlation | 100% | ☐ |

---

### Query Performance (Phase 3)
| Query | Expected | Actual | Pass/Fail |
|-------|----------|--------|-----------|
| Simple range | <1 sec | ___ sec | ☐ |
| Aggregation | <2 sec | ___ sec | ☐ |
| Join query | <3 sec | ___ sec | ☐ |
| Complex stats | <2 sec | ___ sec | ☐ |

---

### Analytics (Phase 4)
| Metric | Expected | Actual | Pass/Fail |
|--------|----------|--------|-----------|
| Heating cycles | 2-4 | ___ | ☐ |
| Avg intensity | 40-60% | ___% | ☐ |
| Overshoot | 0-0.5°C | ___°C | ☐ |
| Forecast accuracy (MAE) | <2°C | ___°C | ☐ |
| Notification response rate | 80-100% | __% | ☐ |

---

### Export & Backup (Phase 5)
| Check | Expected | Pass/Fail |
|-------|----------|-----------|
| CSV file created | Yes | ☐ |
| CSV row count | 500-1000 | ☐ |
| Backup file created | Yes | ☐ |
| Backup restored | Successfully | ☐ |
| Data integrity | 100% match | ☐ |

---

### Dashboard (Phase 6)
| Component | Expected | Pass/Fail |
|-----------|----------|-----------|
| Event log card | Shows 10 events | ☐ |
| Temperature graph | Smooth curve | ☐ |
| Heating intensity | Correlates with temp | ☐ |
| Forecast comparison | ±2°C error band | ☐ |
| Auto-refresh | Works correctly | ☐ |

---

### Performance & Stress (Phase 7)
| Test | Expected | Pass/Fail |
|------|----------|-----------|
| High frequency data | Zero data loss | ☐ |
| Concurrent queries | All complete | ☐ |
| Response times | <5 sec | ☐ |
| CPU usage | <50% | ☐ |
| Memory usage | <1 GB | ☐ |

---

## Test Execution Record

**Test Date**: ____________________
**Tester Name**: ____________________
**Environment**: ☐ Test | ☐ Production
**Start Time**: __:__ **End Time**: __:__

### Phase Results

**Phase 1 - Data Collection**
- Status: ☐ PASS | ☐ FAIL
- Data points collected: _________
- Issues: ___________________________

**Phase 2 - Data Validation**
- Status: ☐ PASS | ☐ FAIL
- Invalid rows found: _________
- Issues: ___________________________

**Phase 3 - Query Performance**
- Status: ☐ PASS | ☐ FAIL
- Slowest query: _____ sec
- Issues: ___________________________

**Phase 4 - Analytics**
- Status: ☐ PASS | ☐ FAIL
- Accuracy MAE: _____°C
- Issues: ___________________________

**Phase 5 - Export & Backup**
- Status: ☐ PASS | ☐ FAIL
- Files created: _________
- Issues: ___________________________

**Phase 6 - Dashboard**
- Status: ☐ PASS | ☐ FAIL
- Components working: _________
- Issues: ___________________________

**Phase 7 - Performance**
- Status: ☐ PASS | ☐ FAIL
- Data loss during stress: ☐ Yes | ☐ No
- Issues: ___________________________

---

## Overall Test Result

**Total Phases**: 7
**Passed**: ___ / 7
**Failed**: ___ / 7

**Overall Status**: ☐ PASS | ☐ FAIL | ☐ CONDITIONAL

---

## Critical Issues Found

### Issue #1
- **Phase**: ____________
- **Severity**: 🔴 CRITICAL | 🟡 HIGH | 🟢 LOW
- **Description**: ___________________________
- **Impact**: ___________________________
- **Resolution**: ___________________________
- **Re-test**: ☐ PASS | ☐ FAIL

### Issue #2
- **Phase**: ____________
- **Severity**: 🔴 CRITICAL | 🟡 HIGH | 🟢 LOW
- **Description**: ___________________________
- **Impact**: ___________________________
- **Resolution**: ___________________________
- **Re-test**: ☐ PASS | ☐ FAIL

---

## Recommendations

1. ___________________________
2. ___________________________
3. ___________________________

---

## Sign-Off

**Tester**: __________________________

**QA Lead**: __________________________

**Date**: __________________________

**Approved for**: ☐ Phase 2 Implementation | ☐ Fix Issues | ☐ Hold Deployment

---

## Appendix: Reference Data

### Sample InfluxDB Responses

**Event Query Result**:
```
time          event_type      room_temp   target_temp
────────────────────────────────────────────────────
08:30:00      heating_started 17.5        21.0
13:00:00      heating_stopped 21.1        21.0
14:25:00      notification_sent 21.0      21.0
14:27:00      user_responded  21.0        21.0
```

**Aggregation Query Result**:
```
time          mean_temp   mean_intensity   count
─────────────────────────────────────────────────
08:00-09:00   17.2        75              120
09:00-10:00   18.1        60              120
10:00-11:00   19.0        45              120
```

---

**Comprehensive Data Testing Test Case**: ✅ Complete & Ready for Execution

