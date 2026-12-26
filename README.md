# zmk-config

[ZMK](https://zmk.dev/) firmware configuration for Corne and Totem split keyboards.

## Targets

Built via GitHub Actions (`.github/workflows/build.yml` and `build.yaml`):

- **Corne**: `corne_left` and `corne_right` (`nice_view`), plus `corne-settings-reset`
- **Totem**: `seeeduino_xiao_ble` peripheral halves (`totem_left`, `totem_right`), `totem_dongle` (`dongle_screen`), plus `totem-settings-reset`

Shared layers and behaviors live under `config/layout/`.
