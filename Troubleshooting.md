### ❗ No Data / Sensors Unavailable
- Check if your Envertech gateway is online.
- Verify that the Station ID is correct.
- Try lowering the scan interval.

### ❗ API returns Status != 0
Envertech API may temporarily refuse requests.
Try again later or reduce polling.

### ❗ “Integration failed to set up”
Enable debug logging:

```yaml
logger:
  logs:
    custom_components.envertech_solar: debug