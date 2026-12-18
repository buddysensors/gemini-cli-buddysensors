# BuddySensors

The `buddysensors` MCP server is the user's own BuddySensors account: OilBuddy (heating-oil tank
gauge camera), SaltBuddy (water-softener salt camera), PowerBuddy (power outage alerts) and AirBuddy
(CO₂, temperature and humidity).

- The first call opens a browser to sign in to BuddySensors and choose what you may do. Use
  `/mcp auth buddysensors` to sign in again.
- Start with `list_devices`. Devices report on their own schedule: don't ask again before a device's
  `next_update_expected`.
- For how full an oil tank is, call `get_latest_photo` and read the float gauge in the photo.
- Changes (adding a device, settings, report emails) return a preview and a `confirm_token` first.
  Show the preview to the user and call again with the token only if they agree.
- For a new device, use the `set_up_device` prompt or `get_setup_guide`: the user does the physical
  steps, you check the sticker code and add the device.
