# Office Heating Automation

A comprehensive, intelligent heating automation system for office environments using Home Assistant, integrated with weather forecasting, presence detection, and smart notifications.

## 📍 Documentation Location

All planning and design documentation is stored in the **`docs/`** directory of this repository:
- Full documentation: `/config/ClaudeProjects/Office_Heating/docs/`
- This ensures complete context preservation for future conversations

**Key Documentation Files:**
- `docs/OFFICE_HEATING_AUTOMATION_PLAN.md` - Complete technical specification
- `docs/OFFICE_HEATING_ARCHITECTURE.md` - System design and diagrams
- `docs/OFFICE_HEATING_TEST_PLAN.md` - Comprehensive test specifications
- `docs/OFFICE_HEATING_INFLUXDB_EVENT_LOGGING.md` - Data storage design
- `docs/GITHUB_INTEGRATION_AND_ITERATIVE_APPROACH.md` - Development workflow
- `docs/OFFICE_HEATING_QUICK_REFERENCE.md` - Developer lookup guide

## Features

- **Intelligent Heating Control**: Automatic heating activation based on presence, temperature, and outdoor conditions
- **Weather Integration**: Real-time weather data from Met.no with forecast-based preheating
- **Presence Detection**: Automatic heating mode adjustment based on occupancy
- **Door-Aware Heating**: Different heating strategies for door open/closed scenarios
- **Calendar Integration**: Work-from-home scheduling with pre-heating
- **Smart Notifications**: Context-aware alerts for manual interventions
- **Event Logging**: Comprehensive event history with InfluxDB storage
- **Dashboard**: Real-time monitoring with event logs and analytics
- **Multi-Strategy Heating**: Underfloor heating + YETI AC/heater for fast heating

## Quick Links

- [System Architecture](docs/OFFICE_HEATING_ARCHITECTURE.md)
- [Core Automation Plan](docs/OFFICE_HEATING_AUTOMATION_PLAN.md)
- [Test Plan](docs/OFFICE_HEATING_TEST_PLAN.md)
- [Data Storage & Analytics](docs/DATA_STORAGE_AND_ANALYTICS_SUMMARY.md)
- [Quick Reference](docs/OFFICE_HEATING_QUICK_REFERENCE.md)
- [Development Workflow](docs/GITHUB_INTEGRATION_AND_ITERATIVE_APPROACH.md)

## Hardware Setup

### Sensors & Devices
- **MoesThermostatOffice01**: Zigbee thermostat controlling underfloor heating
- **PresenceSensorOffice01**: Presence detection + temperature & luminosity sensor
- **DoorSensorOffice01**: Door open/close detection
- **GW2000A**: Outdoor temperature and environmental sensors
- **YETI Device**: AC/heater unit on hallway for fast heating

### Network Configuration
- **Coordinator**: Home Assistant Yellow (built-in radio) + Sonoff Zigbee 3.0 USB Dongle Plus V2
- **Zigbee2MQTT**: Channel 11
- **ZHA**: Channel 20
- **MQTT Broker**: Mosquitto with dedicated user credentials

## Project Structure

```
office-heating-automation/
├── .github/workflows/          # CI/CD automation
│   ├── test.yml               # YAML validation, automation testing
│   ├── lint.yml               # Code quality checks
│   ├── docs-build.yml         # Documentation building
│   └── deploy.yml             # Deployment automation
├── docs/                       # Documentation files
│   ├── OFFICE_HEATING_AUTOMATION_PLAN.md           # Main specification (1000+ lines)
│   ├── OFFICE_HEATING_ARCHITECTURE.md              # System design & diagrams
│   ├── OFFICE_HEATING_TEST_PLAN.md                 # Test specifications (48+ tests)
│   ├── OFFICE_HEATING_TEST_EXECUTION_CHECKLIST.md  # Test tracking
│   ├── OFFICE_HEATING_TEST_PLAN_SUMMARY.md         # Test executive summary
│   ├── OFFICE_HEATING_INFLUXDB_EVENT_LOGGING.md    # Data storage design
│   ├── OFFICE_HEATING_DATA_TESTING_TEST_CASE.md    # TC-DATA-001 comprehensive testing
│   ├── DATA_STORAGE_AND_ANALYTICS_SUMMARY.md       # Storage strategy overview
│   ├── OFFICE_HEATING_PLAN_ENHANCEMENTS.md         # Advanced features
│   ├── OFFICE_HEATING_QUICK_REFERENCE.md           # Developer lookup guide
│   └── GITHUB_INTEGRATION_AND_ITERATIVE_APPROACH.md # Development workflow (6 sprints)
├── automations/               # Home Assistant automations
│   ├── heating_activation.yaml
│   ├── door_management.yaml
│   ├── calendar_integration.yaml
│   ├── notification_dispatcher.yaml
│   ├── event_logger.yaml
│   ├── away_mode.yaml
│   └── weather_compensation.yaml
├── scripts/                   # Home Assistant scripts
│   ├── work_from_home_checkin.yaml
│   ├── test_data_generator.py
│   └── backup_script.sh
├── dashboard/                 # Lovelace dashboard views
│   └── office_heating_dashboard.yaml
├── config/                    # Home Assistant configuration
│   ├── input_boolean.yaml     # Toggle switches
│   ├── input_number.yaml      # Numeric inputs
│   └── template_sensor.yaml   # Computed sensors
├── tests/                     # Test automation scripts
│   ├── test_heating_activation.py
│   ├── test_door_management.py
│   ├── test_calendar_integration.py
│   ├── test_data_integrity.py
│   └── ... (additional test files)
├── templates/                 # Helper templates
│   ├── entity_mappings.yaml   # Entity ID reference table
│   └── mqtt_topics.yaml       # MQTT topic definitions
├── .gitignore
├── README.md                  # This file
├── CHANGELOG.md               # Version history
├── VERSION                    # Current version number
└── LICENSE
```

## Installation & Setup

### Prerequisites
- Home Assistant 2024.10 or later
- Zigbee2MQTT add-on
- Mosquitto MQTT broker
- InfluxDB add-on (optional but recommended)
- Google Calendar integration (for WFH scheduling)

### Quick Start

1. **Review the Documentation**
   - Start with [docs/OFFICE_HEATING_AUTOMATION_PLAN.md](docs/OFFICE_HEATING_AUTOMATION_PLAN.md)
   - Review [docs/OFFICE_HEATING_ARCHITECTURE.md](docs/OFFICE_HEATING_ARCHITECTURE.md) for system design
   - Check [docs/GITHUB_INTEGRATION_AND_ITERATIVE_APPROACH.md](docs/GITHUB_INTEGRATION_AND_ITERATIVE_APPROACH.md) for sprint planning

2. **Clone the repository**
   ```bash
   git clone https://github.com/yourusername/office-heating-automation.git
   cd office-heating-automation
   ```

3. **Configure Home Assistant**
   - Copy `config/` files to your Home Assistant `/config/` directory
   - Copy `automations/` files to your Home Assistant automations
   - Update entity IDs if different from documented defaults

4. **Deploy Dashboard**
   - Copy `dashboard/` files to your Lovelace configuration
   - Restart Home Assistant

5. **Setup Monitoring (Optional)**
   - Configure InfluxDB integration per [docs/OFFICE_HEATING_INFLUXDB_EVENT_LOGGING.md](docs/OFFICE_HEATING_INFLUXDB_EVENT_LOGGING.md)
   - Create dashboards with historical data

## Development Workflow

### Sprint-Based Development
This project follows a 6-sprint iterative development approach (detailed in [docs/GITHUB_INTEGRATION_AND_ITERATIVE_APPROACH.md](docs/GITHUB_INTEGRATION_AND_ITERATIVE_APPROACH.md)):

- **Sprint 1**: Core heating logic (Week 1)
  - Presence detection, basic activation, temperature monitoring
  - Tests: TC-HEAT-001 to TC-HEAT-005
  - Release: v1.0.0

- **Sprint 2**: Door & temperature management (Week 2)
  - Door-aware heating strategies, PID control
  - Tests: TC-DOOR-001 to TC-TEMP-005
  - Release: v1.1.0

- **Sprint 3**: Calendar & weather integration (Week 3)
  - Google Calendar integration, Met.no weather
  - Tests: TC-CAL-001 to TC-WEATHER-005
  - Release: v1.2.0

- **Sprint 4**: Notifications & event logging (Week 4)
  - Smart notifications, InfluxDB integration
  - Tests: TC-NOTIF-001 to TC-LOG-005
  - Releases: v1.3.0 + v1.4.0

- **Sprint 5**: Dashboard & analytics (Week 5)
  - Lovelace dashboard, event log, analytics
  - Tests: TC-AWAY-001 to E2E tests
  - Release: v1.5.0

- **Sprint 6**: Comprehensive testing & deployment (Week 6)
  - Full system testing (TC-DATA-001)
  - Release: v2.0.0

### Branching Strategy (Git Flow)

- **main**: Production-ready code (protected, requires PR review)
  - Each merge = version release tag
- **develop**: Integration branch for features
  - Receives feature PRs for testing
- **feature/***: Feature development branches
  - Examples: `feature/heating-activation`, `feature/calendar-integration`
- **bugfix/***: Hotfix branches for main
- **release/***: Release preparation branches

### Version Numbering

Using Semantic Versioning (MAJOR.MINOR.PATCH):
- **v1.0.0** - v1.5.0: Feature releases (sprints 1-5)
- **v2.0.0**: Major release after comprehensive testing

## Testing

### Test Coverage (48+ Test Cases)

**Test Suites:**
1. **TC-HEAT-001 to TC-HEAT-005**: Heating activation and control
2. **TC-DOOR-001 to TC-DOOR-005**: Door-aware heating strategies
3. **TC-TEMP-001 to TC-TEMP-005**: Temperature control and PID tuning
4. **TC-CAL-001 to TC-CAL-005**: Calendar integration and WFH scheduling
5. **TC-WEATHER-001 to TC-WEATHER-005**: Weather and forecast integration
6. **TC-NOTIF-001 to TC-NOTIF-005**: Smart notifications and alerts
7. **TC-LOG-001 to TC-LOG-005**: Event logging and data storage
8. **TC-AWAY-001 to TC-AWAY-005**: Away mode and absence detection
9. **TC-OVERRIDE-001 to TC-OVERRIDE-005**: Manual overrides and controls
10. **TC-DATA-001**: Comprehensive data integrity testing (7 phases)

**Test Execution:**
- See [docs/OFFICE_HEATING_TEST_PLAN.md](docs/OFFICE_HEATING_TEST_PLAN.md) for detailed test specifications
- Use [docs/OFFICE_HEATING_TEST_EXECUTION_CHECKLIST.md](docs/OFFICE_HEATING_TEST_EXECUTION_CHECKLIST.md) for tracking
- Reference [docs/OFFICE_HEATING_TEST_PLAN_SUMMARY.md](docs/OFFICE_HEATING_TEST_PLAN_SUMMARY.md) for executive summary

### Running Tests Locally

```bash
# Run YAML validation
./scripts/validate_yaml.sh

# Run automation tests
./scripts/test_automations.sh

# Run data integrity tests
python tests/test_data_integrity.py

# Run all tests
./scripts/run_all_tests.sh
```

## Configuration Variables

Key configuration variables (see [docs/OFFICE_HEATING_QUICK_REFERENCE.md](docs/OFFICE_HEATING_QUICK_REFERENCE.md) for full list):

| Variable | Default | Description |
|----------|---------|-------------|
| `heating_target_temperature` | 21 | Target room temperature (°C) |
| `heating_start_delay` | 300 | Delay before activating heat (seconds) |
| `max_heating_intensity` | 100 | Maximum heating power (%) |
| `door_open_heating_delay` | 120 | Delay for YETI activation when door open (s) |
| `absence_threshold` | 3600 | Time to trigger away mode (seconds) |
| `forecast_preheating_hours` | 2 | Hours ahead to check for warming forecast |
| `pid_proportional_gain` | 2.0 | PID P gain for temperature control |
| `pid_integral_gain` | 0.1 | PID I gain for temperature control |
| `pid_derivative_gain` | 0.5 | PID D gain for temperature control |

## Monitoring & Analytics

### InfluxDB Measurements (if enabled)
- **heating_events**: All heating-related events with context
- **sensor_data**: Temperature and sensor readings (5-min intervals)
- **forecast_data**: Weather forecast information (hourly updates)
- **performance_metrics**: System performance data (10-min intervals)

For detailed data storage specifications, see [docs/OFFICE_HEATING_INFLUXDB_EVENT_LOGGING.md](docs/OFFICE_HEATING_INFLUXDB_EVENT_LOGGING.md)

### Dashboard Components
- Real-time temperature display
- Heating status and intensity
- Event log with timestamps
- Weather forecast graph
- System performance metrics
- Historical trend analysis

## Automation Examples

### Basic Heating Activation (TC-HEAT-001)
See [docs/OFFICE_HEATING_AUTOMATION_PLAN.md](docs/OFFICE_HEATING_AUTOMATION_PLAN.md) for full automation specs:

```yaml
- id: heat_activation
  alias: "Office Heat - Activation"
  trigger:
    - platform: template
      value_template: "{{ states('sensor.office_presence') == 'on' }}"
  condition:
    - condition: numeric_state
      entity_id: sensor.office_temperature
      below: 21
    - condition: numeric_state
      entity_id: sensor.outdoor_temperature
      below: "{{ states('sensor.office_temperature') }}"
  action:
    - service: input_boolean.turn_on
      entity_id: input_boolean.office_heating_active
```

## Troubleshooting

### Common Issues

**Heating not activating**
1. Verify presence sensor is reporting correctly
2. Check temperature thresholds are met
3. Review automation trigger conditions
4. Check Home Assistant logs for errors
5. See [docs/OFFICE_HEATING_QUICK_REFERENCE.md](docs/OFFICE_HEATING_QUICK_REFERENCE.md) troubleshooting section

**Notifications not sending**
1. Verify notification service configuration
2. Check notification condition logic
3. Ensure phone integration is active
4. Review MQTT message delivery
5. Check Home Assistant logs

**Data not logging to InfluxDB**
1. Verify InfluxDB integration is enabled
2. Check InfluxDB connection status
3. Verify retention policies are created
4. Review Home Assistant logs for connectivity
5. See [docs/OFFICE_HEATING_INFLUXDB_EVENT_LOGGING.md](docs/OFFICE_HEATING_INFLUXDB_EVENT_LOGGING.md)

## Contributing

1. Create a feature branch: `git checkout -b feature/my-feature`
2. Make changes and test thoroughly using test plan
3. Submit a Pull Request with detailed description referencing relevant test cases
4. Address code review feedback
5. Merge to develop after approval
6. Release to main after comprehensive testing per sprint criteria

See [docs/GITHUB_INTEGRATION_AND_ITERATIVE_APPROACH.md](docs/GITHUB_INTEGRATION_AND_ITERATIVE_APPROACH.md) for detailed development workflow.

## Documentation Context Preservation

All planning, design, and specification documentation is maintained in the `docs/` directory:

```
docs/
├── OFFICE_HEATING_AUTOMATION_PLAN.md           # 1000+ lines - Core specification
├── OFFICE_HEATING_ARCHITECTURE.md              # 500+ lines - System design & diagrams
├── OFFICE_HEATING_TEST_PLAN.md                 # 4000+ lines - 48+ test specifications
├── OFFICE_HEATING_TEST_EXECUTION_CHECKLIST.md  # 500+ lines - Test tracking
├── OFFICE_HEATING_TEST_PLAN_SUMMARY.md         # 800+ lines - Test summary
├── OFFICE_HEATING_INFLUXDB_EVENT_LOGGING.md    # 3000+ lines - Data storage design
├── OFFICE_HEATING_DATA_TESTING_TEST_CASE.md    # 2000+ lines - TC-DATA-001 testing
├── DATA_STORAGE_AND_ANALYTICS_SUMMARY.md       # 1000+ lines - Storage strategy
├── OFFICE_HEATING_PLAN_ENHANCEMENTS.md         # 400+ lines - Advanced features
├── OFFICE_HEATING_QUICK_REFERENCE.md           # 300+ lines - Developer lookup
└── GITHUB_INTEGRATION_AND_ITERATIVE_APPROACH.md # 4000+ lines - Development workflow
```

**Total Documentation: 16,500+ lines of specification and design**

This comprehensive documentation ensures that all conversation context, design decisions, and implementation details are preserved for future development work. Each document is cross-referenced and interconnected to maintain continuity.

### Accessing Documentation in Future Conversations

To access all context and maintain conversation continuity:
1. Reference documents in `docs/` directory
2. Cite specific line numbers or sections
3. Include document file paths for clarity
4. Use documentation index for quick navigation

## License

This project is licensed under the MIT License - see LICENSE file for details.

## Support & Documentation

- **Full Documentation**: See [docs/](docs/) directory
- **Quick Reference**: [OFFICE_HEATING_QUICK_REFERENCE.md](docs/OFFICE_HEATING_QUICK_REFERENCE.md)
- **Architecture**: [OFFICE_HEATING_ARCHITECTURE.md](docs/OFFICE_HEATING_ARCHITECTURE.md)
- **Test Plan**: [OFFICE_HEATING_TEST_PLAN.md](docs/OFFICE_HEATING_TEST_PLAN.md)
- **Data Storage**: [OFFICE_HEATING_INFLUXDB_EVENT_LOGGING.md](docs/OFFICE_HEATING_INFLUXDB_EVENT_LOGGING.md)
- **Development**: [GITHUB_INTEGRATION_AND_ITERATIVE_APPROACH.md](docs/GITHUB_INTEGRATION_AND_ITERATIVE_APPROACH.md)

## Status

**Current Version**: v0.1.0 (Planning Phase Complete)

Development timeline:
- ✅ Planning & Documentation (Completed - Week 1)
- ⏳ Sprint 1: Core heating logic (Ready to Start)
- ⏳ Sprint 2-6: Feature implementation (Planned)

---

**Last Updated**: 2025-10-28
**Repository**: office-heating-automation
**Platform**: Home Assistant Yellow with Zigbee2MQTT
**Documentation Location**: `/config/ClaudeProjects/Office_Heating/docs/`
