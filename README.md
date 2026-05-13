# VeSync (offline-fix) — Home Assistant custom integration

A drop-in replacement for the built-in `vesync` integration that **does not crash setup when any VeSync device is offline**.

## Why this exists

Since Home Assistant Core **2026.2.0**, the built-in VeSync integration calls `manager.check_firmware()` during `async_setup_entry` without exception handling. If even one of your devices is offline, the underlying `pyvesync` library raises `VeSyncServerError` with code `-11300030 device offline`, which kills the entire integration. Result: **none of your VeSync devices load**, and every automation that touches them fails to validate.

Tracking:
- HA Core issue **[#162329](https://github.com/home-assistant/core/issues/162329)** — VeSync stopped working after upgrade to core-2026.2.0
- HA Core PR **[#167254](https://github.com/home-assistant/core/pull/167254)** (still draft) — wraps `check_firmware()` in try/except
- `pyvesync` issue **[#504](https://github.com/webdjoe/pyvesync/issues/504)**

The HA maintainers have stalled the PR pending a library-side fix in `pyvesync`. This custom integration ships PR #167254's patch now so your devices come back online.

## What's changed vs. upstream

This repo vendors the exact `homeassistant/components/vesync/` tree from `home-assistant/core@d3b2be7` (HA dev branch as of late April 2026) with a **single 4-line patch** to `__init__.py`:

```python
# Before (upstream — crashes on offline devices)
await manager.update()
await manager.check_firmware()

# After (this fork — logs warning, continues)
await manager.update()
try:
    await manager.check_firmware()
except VeSyncServerError as err:
    _LOGGER.warning("Unable to check firmware for all devices: %s", err)
```

`manifest.json` is updated with:
- `version: "1.0.0"` (required for custom integrations)
- `codeowners: ["@fratei"]`
- `documentation` and `issue_tracker` pointing here
- `name: "VeSync (offline-fix)"`

Everything else (entity platforms, services, config flow, translations, etc.) is **byte-for-byte identical** to upstream.

## Installation (via HACS)

1. In HACS → **Integrations** → ⋮ → **Custom repositories**
2. Add `https://github.com/fratei/ha-vesync-offline-fix` with category **Integration**
3. Install **VeSync (offline-fix)**
4. **Restart Home Assistant**
5. The existing `vesync` config entry will automatically use this version (HA prefers `custom_components/` over built-in)
6. Verify in **Settings → Devices & Services → VeSync** — status should be "Loaded"

No reconfiguration required — your existing VeSync account stays connected.

## Removal

When upstream eventually merges the fix (or a future HA Core release embeds it):

1. HACS → VeSync (offline-fix) → Remove
2. Restart Home Assistant
3. Built-in `vesync` integration takes over again

## Compatibility

- Home Assistant Core: **2026.2.0+**
- `pyvesync`: 3.4.1 (pinned by manifest; same as upstream)
- Tested on: HA Core 2026.5.1 with 4 VeSync air purifiers (3 online, 1 intermittent)

## License

Apache-2.0 (inherited from `home-assistant/core`).

Vendored source: <https://github.com/home-assistant/core/tree/d3b2be7e869de344a903e54475937e25bd4555c8/homeassistant/components/vesync>
