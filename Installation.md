# Installation

## Install via Homebridge UI (recommended)

1. Open Homebridge Config UI X
2. Go to **Plugins**
3. Search for **homebridge-frontier-silicon-plugin**
4. Click **Install**
5. Configure the plugin via the UI
6. Restart Homebridge

No manual JSON editing is required.
# Configuration

Configuration is done entirely through the Homebridge UI.

## Required fields
- Name
- IP address of the radio
- FSAPI PIN (default: 1234)

## Optional settings
- Poll interval
- Speaker service
- Volume slider
- Station presets

# Presets & Stations

This plugin uses **radio presets**, not direct station URLs.

## Important
- Presets must be saved on the radio itself first
- Preset numbers in Homebridge are **1-based**
- Internally mapped to FSAPI preset keys (0-based)

## Behavior
- Preset switches are exclusive
- Selecting one station deselects the others
