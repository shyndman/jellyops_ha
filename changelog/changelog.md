## Changelog

### 2.0.2

- Upgrade jellyfin-apiclient-python to 1.21.0
- Remove deprecated `CONNECTION_CLASS` config flow attribute (`iot_class` is declared in `manifest.json`)

### 2.0.1

- Upgrade jellyfin-apiclient-python to 1.18.0 for Jellyfin 12 authentication support
- Use `ApiKey` in direct audio and video stream URLs instead of the disabled legacy `api_key` parameter

### 2.0.0

- Rename the project, integration, and Home Assistant domain to JellyOps
- Require existing installations to remove and re-add the integration
- Require Home Assistant 2026.3 or newer for local brand asset support
- Bundle transparent standard and high-DPI JellyOps icon assets
- Include series title, season number, and episode number only for episode session attributes

### 1.1.2

- Handle `ManualPlaylistsFolder` type

### 1.1.1

- Fix `async_get_registry` warning

# 1.1.0

- Allow empty passwords
- Allow device deletion
- Add link to device
- Disable player by default
- Fix max channels
- Return appropriate mime-types

### 1.0.10

- Revert ignore folders

### 1.0.9

- Adjust for 2022.02
- Ignore folders

### 1.0.8

- Fix browse service (#21)

### 1.0.7

- Fix error handling

### 1.0.6

- Fix exception when item is not playable

### 1.0.5

- Fix IoT class
- Fix media play

### 1.0.4

- Fix Playlist folder

### 1.0.3

- Fix cast
- Info in YAMC

### 1.0.2

- Do not throttle data update

### 1.0.1

- Config flow fixes

### 1.0.0

- Initial public release
