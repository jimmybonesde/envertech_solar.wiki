
The following options are available when adding or editing the integration:

### Station ID
Required.  
Your Envertech station identifier (32-character hex string).

### Scan Interval
Optional (default: 300 seconds).  
Defines how often the cloud API is polled.

### Debug Logging
You can enable debug logging in Home Assistant:

```yaml
logger:
  default: info
  logs:
    custom_components.envertech_solar: debug