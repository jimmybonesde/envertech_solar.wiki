
This section is for contributors working on the integration.

## Project Goals
- Reliable data polling from the Envertech cloud
- Full panel-level monitoring
- Detect gateways, inverters, and history values
- Provide clean Home Assistant entities
- Community-driven API documentation

## Bash Script for API Testing
You can use this script to explore the API and validate data:

👉 (Paste your full script here in a code block)

Feel free to improve the script and share findings in the Discussions section.

## Structure of the Integration
custom_components/envertech_solar/

├── init.py

├── config_flow.py

├── manifest.json

├── sensor.py

└── coordinator.py

### Contributions Welcome
- Add new sensors  
- Improve error handling  
- Map additional API fields  
- Create better long-term statistics  
- Rewrite polling logic  
- Add local gateway support (future)
