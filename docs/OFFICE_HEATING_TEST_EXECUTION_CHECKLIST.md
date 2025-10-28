# Office Heating Automation - Test Execution Checklist

**Version**: 1.0
**Purpose**: Track test execution and results
**Status**: Ready for test phase

---

## Pre-Test Verification Checklist

### Environment Setup
- [ ] Home Assistant version: ____________ (2025.x.x+)
- [ ] Zigbee2MQTT running and healthy
- [ ] Mosquitto MQTT broker operational
- [ ] All devices paired and responding:
  - [ ] MoesThermostatOffice01
  - [ ] PresenceSensorOffice01
  - [ ] DoorSensorOffice01
  - [ ] GW2000A (outdoor temp)
  - [ ] Office shutter control
  - [ ] YETI heater (if available)
- [ ] Google Calendar configured and accessible
- [ ] Met.no weather integration installed
- [ ] Nokia XR21 notification device available
- [ ] Developer tools accessible (Services, States, Events)

### File Preparation
- [ ] automations.yaml loaded (no syntax errors)
- [ ] input_booleans configured
- [ ] input_numbers configured
- [ ] sensors/MQTT topics ready
- [ ] scripts.yaml ready for WFH script
- [ ] Dashboard view created (placeholder)

### Data Preparation
- [ ] Test calendar created with dummy events
- [ ] Test data fixtures prepared
- [ ] Log file ready to track results
- [ ] Test execution started: ____________ (date/time)
- [ ] Tester name: ____________
- [ ] Environment: ____________ (test/production)

---

## TEST SUITE 1: Heating Activation & Control

### TC-HEAT-001: Basic Presence Detection Trigger

**Status**: ⬜ Not Started | 🟨 In Progress | ✅ Passed | ❌ Failed

- [ ] Preconditions verified
- [ ] Motion sensor state set to ON
- [ ] Wait 1 minute: Heating not active? ✅
- [ ] Wait 5+ minutes total: Heating active? ✅
- [ ] MQTT heating_active = "true"? ✅
- [ ] Event logged with 🔥 icon? ✅
- [ ] Dashboard shows heating active? ✅

**Result**: ⬜ | 🟨 | ✅ | ❌

**Notes/Issues**: ________________________________________________

**Re-test Date**: ________________ **Result**: ✅ | ❌

---

### TC-HEAT-002: Temperature Threshold Validation

**Scenario A - Room Already Warm**:
- [ ] Room temp: 21.5°C (above target)
- [ ] Heating NOT activated? ✅
- [ ] MQTT heating_active = "false"? ✅

**Result A**: ✅ | ❌

**Scenario B - Outdoor Warmer**:
- [ ] Outdoor: 22°C (warmer than room 18°C)
- [ ] Heating NOT activated? ✅
- [ ] Passive heating suggested? ✅

**Result B**: ✅ | ❌

**Scenario C - All Conditions Met**:
- [ ] Room: 18°C, Outdoor: 8°C
- [ ] Heating activates? ✅
- [ ] Proper mode selected? ✅

**Result C**: ✅ | ❌

**Overall Result**: ✅ | ❌

**Notes**: ________________________________________________

---

### TC-HEAT-003: Door State Switching

**Scenario A - Door Closed**:
- [ ] Thermostat mode: "heat" ✅
- [ ] YETI heater: OFF ✅
- [ ] Target: 21°C ✅
- [ ] Mode: "door_closed" ✅

**Result A**: ✅ | ❌

**Scenario B - Door Opens**:
- [ ] YETI activates within 10 sec ✅
- [ ] Target increases to 22°C ✅
- [ ] Mode: "door_open" ✅

**Result B**: ✅ | ❌

**Scenario C - Door Closes**:
- [ ] YETI deactivates ✅
- [ ] Target back to 21°C ✅
- [ ] Mode: "door_closed" ✅

**Result C**: ✅ | ❌

**Overall Result**: ✅ | ❌

**Notes**: ________________________________________________

---

### TC-HEAT-004: YETI Heater Activation

- [ ] YETI device available and responding
- [ ] Command sent within 10 seconds ✅
- [ ] YETI state changes to "heating" ✅
- [ ] Temperature rises 2°C in 10 min ✅
- [ ] MQTT: office/climate/yeti_active = "true" ✅
- [ ] Event: "YETI Heater Activated" ✅

**Result**: ✅ | ❌

**Notes**: ________________________________________________

---

### TC-HEAT-005: Heating Intensity Control

- [ ] Initial intensity ~30% ✅
- [ ] Decreases as room warms ✅
- [ ] At target ±0.5°C: Intensity ~0% ✅
- [ ] MQTT: office/climate/intensity updates ✅
- [ ] Changing Kp affects intensity ✅

**Result**: ✅ | ❌

**Tuning Notes**:
- Kp adjustment: ________________
- Ki adjustment: ________________
- Kd adjustment: ________________

---

**Suite 1 Summary**:
- Total Tests: 5
- Passed: _____ / Passed: _____ / Failed: _____
- Overall: ✅ PASS | ❌ FAIL

---

## TEST SUITE 2: Door Management

### TC-DOOR-001: Door Open Detection
- [ ] Door closed: Sensor = "off" ✅
- [ ] Door open: Sensor = "on" ✅
- [ ] State change within 2 sec ✅
- [ ] MQTT reflects state ✅

**Result**: ✅ | ❌

---

### TC-DOOR-002: Door Open Alert Timing
- [ ] 5 min: No alert ✅
- [ ] 10 min: Alert sent ✅
- [ ] Notification content correct ✅
- [ ] Event logged ✅

**Result**: ✅ | ❌

---

### TC-DOOR-003: Close Door Notification Content
- [ ] Title: "⚠️ Office Door Open" ✅
- [ ] Message includes current temp ✅
- [ ] Message includes target temp ✅
- [ ] Action buttons visible ✅

**Result**: ✅ | ❌

---

### TC-DOOR-004: User Confirmation Response
- [ ] "Door Closed" button works ✅
- [ ] Response logged ✅
- [ ] Response time tracked ✅
- [ ] Alert suppressed for 1h ✅

**Result**: ✅ | ❌

---

### TC-DOOR-005: Heating Strategy Switch
- [ ] Door open → YETI activates ✅
- [ ] Door close → YETI deactivates ✅
- [ ] Target adjusts correctly ✅
- [ ] Response time <10 sec ✅

**Result**: ✅ | ❌

---

**Suite 2 Summary**:
- Total Tests: 5
- Passed: _____ / Failed: _____
- Overall: ✅ PASS | ❌ FAIL

---

## TEST SUITE 3: Temperature Control

### TC-TEMP-001: Target Temperature Reached
- [ ] Room reaches target ✅
- [ ] Time appropriate (<10 min) ✅
- [ ] No overshoot >0.5°C ✅
- [ ] Heating stops ✅
- [ ] Event logged ✅

**Result**: ✅ | ❌

---

### TC-TEMP-002: Temperature Overshoot
- [ ] Max overshoot <0.5°C ✅
- [ ] PID prevents oscillation ✅
- [ ] Smooth approach to target ✅

**Result**: ✅ | ❌

If overshoot > 0.5°C:
- [ ] Recommend increasing Kd
- [ ] Adjust and re-test

---

### TC-TEMP-003: Slow Heating Detection
- [ ] Progress monitored ✅
- [ ] Warning at 15+ min lag ✅
- [ ] Alert at stall (10+ min no change) ✅

**Result**: ✅ | ❌

---

### TC-TEMP-004: Sensor Failure Handling
- [ ] Offline detected after 10 min ✅
- [ ] Critical alert sent ✅
- [ ] Safe fail (automations disabled) ✅
- [ ] Recovery works ✅

**Result**: ✅ | ❌

---

### TC-TEMP-005: PID Tuning Validation
- [ ] Default: ~10 min to reach, minimal overshoot ✅
- [ ] High Kp: Faster, slight overshoot ✅
- [ ] High Kd: Better damping ✅

**Result**: ✅ | ❌

**Tuning Recommendations**: ________________________________________________

---

**Suite 3 Summary**:
- Total Tests: 5
- Passed: _____ / Failed: _____
- Overall: ✅ PASS | ❌ FAIL

---

## TEST SUITE 4: Calendar Integration

### TC-CAL-001: Calendar Event Detection
- [ ] Event created in calendar
- [ ] Calendar check runs at 22:00 ✅
- [ ] Event detected within 5 min ✅
- [ ] MQTT updated ✅
- [ ] Preheating calculated ✅

**Result**: ✅ | ❌

---

### TC-CAL-002: Keyword Matching
- [ ] "Office Meeting" detected ✅
- [ ] "Work Review" detected ✅
- [ ] "Team Call" detected ✅
- [ ] "Dentist" NOT detected ✅

**Result**: ✅ | ❌

---

### TC-CAL-003: Preheating Start Time
- [ ] Event: 09:00
- [ ] Preheat starts: 08:30 ✅
- [ ] Heating activates on time ✅
- [ ] Target: 21°C ✅

**Result**: ✅ | ❌

---

### TC-CAL-004: WFH Check-in Button
- [ ] Button visible on dashboard ✅
- [ ] Click creates calendar entry ✅
- [ ] Entry visible in Google Calendar ✅
- [ ] Success message shown ✅

**Result**: ✅ | ❌

---

### TC-CAL-005: Calendar Entry Creation
- [ ] Entry title: Contains "office" ✅
- [ ] Entry time: Tomorrow 09:00-17:00 ✅
- [ ] Next morning preheating triggered ✅

**Result**: ✅ | ❌

---

**Suite 4 Summary**:
- Total Tests: 5
- Passed: _____ / Failed: _____
- Overall: ✅ PASS | ❌ FAIL

---

## TEST SUITE 5: Weather & Forecast

### TC-WEATHER-001: Forecast Data Fetch
- [ ] Met.no integration installed ✅
- [ ] weather.met_office entity available ✅
- [ ] Forecast attribute contains data ✅
- [ ] Hourly updates working ✅

**Result**: ✅ | ❌

---

### TC-WEATHER-002: Temperature Trend Analysis
- [ ] Warming trend detected ✅
- [ ] Cooling trend detected ✅
- [ ] Stable trend detected ✅
- [ ] MQTT trends published ✅

**Result**: ✅ | ❌

---

### TC-WEATHER-003: Heating Intensity Adjustment
- [ ] Warming: Intensity reduced 20% ✅
- [ ] Cooling: Intensity increased 20% ✅
- [ ] Adjustment reasonable ✅
- [ ] Event logged ✅

**Result**: ✅ | ❌

---

### TC-WEATHER-004: Passive Heating Suggestion
- [ ] Condition detected ✅
- [ ] Notification sent ✅
- [ ] Message appropriate ✅
- [ ] Only suggested when beneficial ✅

**Result**: ✅ | ❌

---

### TC-WEATHER-005: Forecast Display
- [ ] Current conditions visible ✅
- [ ] 24-hour chart displays ✅
- [ ] 7-day outlook visible ✅
- [ ] Last updated timestamp shown ✅

**Result**: ✅ | ❌

---

**Suite 5 Summary**:
- Total Tests: 5
- Passed: _____ / Failed: _____
- Overall: ✅ PASS | ❌ FAIL

---

## TEST SUITE 6: Notifications

### TC-NOTIF-001: Close Door Alert
- [ ] Alert sent at 10 min ✅
- [ ] Message correct ✅
- [ ] Action buttons present ✅
- [ ] Response tracked ✅

**Result**: ✅ | ❌

---

### TC-NOTIF-002: Open Door Suggestion
- [ ] Condition detected ✅
- [ ] Suggestion sent ✅
- [ ] Message encouraging ✅
- [ ] User action tracked ✅

**Result**: ✅ | ❌

---

### TC-NOTIF-003: Passive Heating Tip
- [ ] Opportunity detected ✅
- [ ] Tip sent ✅
- [ ] Message helpful ✅

**Result**: ✅ | ❌

---

### TC-NOTIF-004: Action Button Response
- [ ] Button click registered ✅
- [ ] Action logged ✅
- [ ] Response time tracked ✅
- [ ] Correct follow-up action ✅

**Result**: ✅ | ❌

---

### TC-NOTIF-005: Critical Alert Delivery
- [ ] Error condition detected ✅
- [ ] Alert sent immediately ✅
- [ ] Bypasses quiet hours ✅
- [ ] Message urgent/clear ✅

**Result**: ✅ | ❌

---

**Suite 6 Summary**:
- Total Tests: 5
- Passed: _____ / Failed: _____
- Overall: ✅ PASS | ❌ FAIL

---

## TEST SUITE 7: Event Logging

### TC-LOG-001: Event Capture
- [ ] Heating event captured ✅
- [ ] All fields populated ✅
- [ ] Timestamp correct ✅

**Result**: ✅ | ❌

---

### TC-LOG-002: MQTT Publishing
- [ ] MQTT topic updated ✅
- [ ] Payload valid JSON ✅
- [ ] Retain flag set ✅

**Result**: ✅ | ❌

---

### TC-LOG-003: Event Filtering
- [ ] "Show All" works ✅
- [ ] "Errors Only" works ✅
- [ ] Time filters work ✅

**Result**: ✅ | ❌

---

### TC-LOG-004: Data Export
- [ ] CSV generated ✅
- [ ] File downloadable ✅
- [ ] Data properly formatted ✅

**Result**: ✅ | ❌

---

### TC-LOG-005: Log Persistence
- [ ] Events persist after restart ✅
- [ ] 7-day retention working ✅
- [ ] No data loss ✅

**Result**: ✅ | ❌

---

**Suite 7 Summary**:
- Total Tests: 5
- Passed: _____ / Failed: _____
- Overall: ✅ PASS | ❌ FAIL

---

## TEST SUITE 8: Absence & Away Mode

### TC-AWAY-001: No Presence Timeout
- [ ] 5 min: Still active ✅
- [ ] 15+ min: Away mode ✅
- [ ] Target changes to 18°C ✅

**Result**: ✅ | ❌

---

### TC-AWAY-002: Away Mode Activation
- [ ] Mode: "away" ✅
- [ ] Target: 18°C ✅
- [ ] YETI: OFF ✅

**Result**: ✅ | ❌

---

### TC-AWAY-003: Away Temperature
- [ ] Correct value from input_number ✅
- [ ] Thermostat set to 18°C ✅

**Result**: ✅ | ❌

---

### TC-AWAY-004: Heating Reduction
- [ ] Intensity reduced ✅
- [ ] Passive heating only ✅

**Result**: ✅ | ❌

---

### TC-AWAY-005: Return to Active
- [ ] Presence detected ✅
- [ ] 5+ min: Mode switches ✅
- [ ] Target: Back to 21°C ✅

**Result**: ✅ | ❌

---

**Suite 8 Summary**:
- Total Tests: 5
- Passed: _____ / Failed: _____
- Overall: ✅ PASS | ❌ FAIL

---

## TEST SUITE 9: Manual Override

### TC-OVERRIDE-001: Override Activation
- [ ] Toggle ON ✅
- [ ] Duration set ✅
- [ ] Automations disabled ✅

**Result**: ✅ | ❌

---

### TC-OVERRIDE-002: Manual Temperature
- [ ] Preset buttons work ✅
- [ ] Thermostat responds ✅
- [ ] No auto adjustments ✅

**Result**: ✅ | ❌

---

### TC-OVERRIDE-003: Override Timeout
- [ ] Timer running ✅
- [ ] Expires after duration ✅
- [ ] Automations resume ✅

**Result**: ✅ | ❌

---

### TC-OVERRIDE-004: Override Cancellation
- [ ] Cancel button works ✅
- [ ] Immediate effect ✅
- [ ] Automations resume ✅

**Result**: ✅ | ❌

---

### TC-OVERRIDE-005: Mode Switching
- [ ] Force open/close works ✅
- [ ] YETI responds ✅
- [ ] Target adjusts ✅

**Result**: ✅ | ❌

---

**Suite 9 Summary**:
- Total Tests: 5
- Passed: _____ / Failed: _____
- Overall: ✅ PASS | ❌ FAIL

---

## END-TO-END TESTS

### E2E-001: Complete Workday Cycle
- [ ] Calendar event pre-heating ✅
- [ ] Room ready by meeting time ✅
- [ ] Forecast adjustment during day ✅
- [ ] Door management with alerts ✅
- [ ] Presence loss → away mode ✅

**Duration**: ___________ (actual)
**Result**: ✅ | ❌

---

### E2E-002: Cold Morning Emergency
- [ ] Fast heating activation ✅
- [ ] YETI assists ✅
- [ ] Reaches target in <20 min ✅

**Duration**: ___________ (actual)
**Result**: ✅ | ❌

---

### E2E-003: Passive Solar Day
- [ ] Warming forecast detected ✅
- [ ] Solar heat utilized ✅
- [ ] Minimal active heating ✅

**Duration**: ___________ (actual)
**Result**: ✅ | ❌

---

**E2E Summary**:
- Total Tests: 3
- Passed: _____ / Failed: _____
- Overall: ✅ PASS | ❌ FAIL

---

## OVERALL TEST SUMMARY

| Test Suite | Total | Passed | Failed | Status |
|-----------|-------|--------|--------|--------|
| Suite 1: Heating | 5 | ___ | ___ | ✅ / ❌ |
| Suite 2: Door | 5 | ___ | ___ | ✅ / ❌ |
| Suite 3: Temp | 5 | ___ | ___ | ✅ / ❌ |
| Suite 4: Calendar | 5 | ___ | ___ | ✅ / ❌ |
| Suite 5: Weather | 5 | ___ | ___ | ✅ / ❌ |
| Suite 6: Notif | 5 | ___ | ___ | ✅ / ❌ |
| Suite 7: Logging | 5 | ___ | ___ | ✅ / ❌ |
| Suite 8: Away | 5 | ___ | ___ | ✅ / ❌ |
| Suite 9: Override | 5 | ___ | ___ | ✅ / ❌ |
| E2E Tests | 3 | ___ | ___ | ✅ / ❌ |
| **TOTAL** | **48** | **___** | **___** | |

**Passing Rate**: _____ / 48 = _____%

**Overall Result**: ✅ PASS | ⚠️ CONDITIONAL | ❌ FAIL

---

## Critical Issues Found

### Issue #1
- **Test**: ________________
- **Severity**: 🔴 Critical | 🟡 High | 🟢 Low
- **Description**: ________________________________________________
- **Impact**: ________________________________________________
- **Resolution**: ________________________________________________
- **Re-test Date**: ________________ **Status**: ✅ | ❌

---

### Issue #2
- **Test**: ________________
- **Severity**: 🔴 Critical | 🟡 High | 🟢 Low
- **Description**: ________________________________________________
- **Impact**: ________________________________________________
- **Resolution**: ________________________________________________
- **Re-test Date**: ________________ **Status**: ✅ | ❌

---

## Performance Metrics

| Metric | Expected | Actual | Status |
|--------|----------|--------|--------|
| Automation response | <10 sec | _____ sec | ✅ / ❌ |
| MQTT publish | <5 sec | _____ sec | ✅ / ❌ |
| Dashboard refresh | <2 sec | _____ sec | ✅ / ❌ |
| Forecast update | Hourly | _____ | ✅ / ❌ |
| Heating activation | <10 sec | _____ sec | ✅ / ❌ |
| Notification send | <30 sec | _____ sec | ✅ / ❌ |

---

## Test Sign-Off

**Tester**: ____________________________

**Date**: ____________________________

**Overall Status**: ✅ PASS | ⚠️ CONDITIONAL | ❌ FAIL

**Comments**:
________________________________________________
________________________________________________
________________________________________________

**Ready for Deployment**: YES ☐ | NO ☐

**Approval**: ____________________________

---

## Appendix: Known Issues & Limitations

### Known Issues
1. ____________________________
2. ____________________________
3. ____________________________

### Workarounds
1. ____________________________
2. ____________________________

### Future Testing
- [ ] Load testing (multiple simultaneous events)
- [ ] Stress testing (rapid state changes)
- [ ] Recovery testing (from failures)
- [ ] Long-running stability test (24h+)

---

**Test Execution Completed**: ____________________________

**Next Phase**: Phase 2 Implementation | Phase 5 Testing | Review & Adjust

