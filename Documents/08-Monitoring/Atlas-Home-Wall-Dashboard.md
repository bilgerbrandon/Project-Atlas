# Atlas Home — Wall Dashboard

**Milestone date:** December 29, 2026  
**Status:** Wall dashboard and doorbell bench-test interface operational; surveillance deployment remains in progress.

## Purpose

Create a single-screen, wall-mounted Home Assistant dashboard for everyday household controls and local camera monitoring. The design prioritizes quick access, a readable clock and weather forecast, and minimal navigation without requiring a paid dashboard subscription.

## Scope

This milestone documents the tablet mount, Reolink PoE doorbell bench test, Home Assistant dashboard, frontend styling, and fullscreen tablet presentation. The later doorbell-triggered camera popup is documented in the [automation follow-up](Atlas-Doorbell-Tablet-Automation.md). It does not certify permanent camera installation, continuous recording, network segmentation, remote access, or complete security-system operation.

## Prerequisites

- Home Assistant Container running on the Project Atlas Ubuntu Docker VM.
- A Reolink PoE video doorbell initialized on the local network and a compatible PoE switch.
- Android tablet with Fully Kiosk Browser and a fitted 3D-printed wall enclosure.
- Home Assistant administrator account for configuration and a separate regular tablet account.
- Mushroom dashboard cards, Card Mod, and Kiosk Mode.
- Existing weather, lighting, media player and doorbell entities. Substitute the local entity IDs in examples.

## Architecture

```mermaid
flowchart LR
    Doorbell["Reolink PoE doorbell"] --> PoE["PoE switch"]
    PoE --> LAN["Local network"]
    LAN --> HA["Home Assistant Container<br/>Ubuntu Docker VM on Proxmox"]
    HA --> Tablet["Android wall tablet<br/>Fully Kiosk Browser"]
    HA --> Admin["Administrator browser"]
    HA --> Lights["Smart lighting"]
    HA --> Media["TV and speaker"]
    HA --> Weather["Weather integration"]
```

The doorbell is connected directly to the local network. Home Assistant provides the dashboard and camera integration. The dedicated TrueNAS camera dataset is planned for a later recording milestone and is not part of the verified video path.

## Implementation

### 1. Bench-test and integrate the doorbell

1. Connect the Reolink doorbell to the PoE network and initialize it in the Reolink client.
2. Set a unique device password; do not reuse the cloud account password.
3. Add the Reolink integration in Home Assistant using the device's local address and device credentials.
4. Use the camera's configured API port and basic service port; leave access restricted to the trusted local network.
5. Check the camera stream, chime, and visitor and person detection entities before mounting the doorbell outdoors.

Home Assistant discovered two devices and 54 entities during the bench test.

### 2. Validate local streaming

The initial live camera preview in the macOS Home Assistant app had approximately 15 seconds of delay. Use the local browser and check the existing go2rtc process and connectivity before changing the Docker network or publishing ports.

On the Ubuntu Docker VM:

```bash
docker exec homeassistant ps aux | grep '[g]o2rtc'
docker inspect --format 'Network mode: {{.HostConfig.NetworkMode}} | Published ports: {{json .NetworkSettings.Ports}}' homeassistant
sudo ss -lntup | grep ':18555'
```

Observed: the go2rtc process was running, Home Assistant used host networking, and TCP port 18555 was listening.

On the administrator's Mac (replace the placeholder with the Docker VM's local address):

```bash
nc -vz -G 3 <HA_HOST> 18555
```

The TCP connection succeeded. The local browser stream was noticeably more responsive; no measured final latency or transport selection was established. No additional public port forwarding was needed for this local test.

### 3. Build a single-view dashboard

Create a new manually managed dashboard and use a Sections view with two adjacent vertical stacks. The camera and status controls occupy the larger left column; weather, lighting, and media controls occupy the right column.

The screen includes:

- A digital clock and date using a Markdown template.
- A live picture-entity card for the Reolink fluent stream.
- Doorbell visitor and person detection status cards.
- Current weather and daily forecast.
- Two individually controlled lights with brightness controls.
- Television and kitchen speaker status.
- Television volume down, mute, and volume up controls.

Example camera card (replace the placeholder entity ID):

```yaml
type: picture-entity
entity: camera.front_door_fluent
camera_image: camera.front_door_fluent
camera_view: live
aspect_ratio: "4:3"
fit_mode: contain
show_name: true
show_state: false
name: Front Door
tap_action:
  action: more-info
```

For the TV, send remote commands through the Android TV Remote integration rather than relying on a volume level attribute that was unavailable for the primary media player.

```yaml
type: custom:mushroom-template-card
primary: Vol +
icon: mdi:volume-plus
color: teal
vertical: true
tap_action:
  action: perform-action
  perform_action: remote.send_command
  target:
    entity_id: remote.living_room_tv
  data:
    command: VOLUME_UP
```

Use VOLUME_DOWN and VOLUME_MUTE for the corresponding buttons. Replace the example remote entity with the actual entity. The volume control was reported working; repeat an in-room functional check during final acceptance.

### 4. Style the dashboard

Home Assistant 2026.11 introduced the built-in Marketplace, replacing a separate HACS installation. Install the compatible default releases of Card Mod (thomasloven/lovelace-card-mod) and Kiosk Mode (NemesisRE/kiosk-mode) through Settings → Marketplace. These are community-maintained frontend extensions; review their source, compatibility, and update notes.

The native clock card displayed its title but not the clock on the tablet. Replacing it with Markdown restored the time display. Card Mod then allowed finer control over type, spacing, and the background.

Example styling:

```yaml
type: markdown
content: |
  **ATLAS HOME**

  # {{ now().strftime('%I:%M %p').lstrip('0') }}

  {{ now().strftime('%A, %B %d') }}
card_mod:
  style:
    .: |
      ha-card {
        background: transparent;
        border: none;
        box-shadow: none;
      }
    ha-markdown$: |
      h1 {
        font-size: 46px !important;
        font-weight: 300 !important;
        line-height: 1.1;
        letter-spacing: -2px;
        margin: 4px 0;
      }
      p {
        margin: 2px 0;
        color: #94a3b8;
        font-size: 13px;
      }
      strong {
        color: #22d3ee;
        font-size: 12px;
        letter-spacing: 2px;
      }
```

Apply the dark appearance to the tablet account and keep the layout on one page.

### 5. Configure the wall tablet

1. Fit the tablet into the printed enclosure and mount it on the wall. PLA flex was sufficient for the fit in this prototype.
2. Open Fully Kiosk Browser and set the dashboard Start URL using the local Home Assistant address.
3. Enable fullscreen presentation and turn off the browser address and action bars.
4. After installing Kiosk Mode, append the query parameter only to the tablet's Start URL:

```text
http://<HA_HOST>:8123/<DASHBOARD_PATH>/<VIEW_PATH>?kiosk
```

5. Use Fully Kiosk's **Goto Start URL** action to reload the page and verify the Home Assistant header and sidebar are gone.

The administrator's normal URL is unchanged. Full Android app lockdown and paid Fully Kiosk features were not required for this presentation.

**Rollback:** Remove the query parameter from the tablet Start URL, use the normal dashboard URL from the administrator browser, or temporarily use `?disable_km`. If Card Mod styling breaks after an update, remove the affected `card_mod` blocks and reload the browser. Uninstall incompatible frontend extensions through Marketplace if necessary. Keep a private copy of the working raw dashboard YAML before future edits.

## Verification

| Check | Result |
| --- | --- |
| Tablet enclosure fit and wall mount | Verified visually |
| Doorbell discovery and live picture | Verified in Home Assistant and on the tablet |
| go2rtc process, local TCP listener, Mac connectivity | Verified by command output |
| Camera responsiveness in local browser | Improved according to hands-on testing |
| Clock and date | Verified on the tablet; Card Mod typography rendered |
| Weather forecast | Rendered on the tablet |
| Lighting brightness controls and media controls | Rendered; complete device-by-device acceptance remains pending |
| TV volume | Reported working; repeat physical verification |
| Fullscreen presentation | Verified visually; browser and Home Assistant navigation bars absent |
| Cold boot, charging run time, long-duration video stability | Not tested |
| Continuous recording and NAS playback | Not implemented or verified |
| Nest thermostat | Setup paused; no climate entity verified |

### Screenshot evidence

Before committing images, create sanitized copies using the project naming convention. Suggested repository location is `Documents/08-Monitoring/Photos/Atlas-Home/`. These are proposed target filenames, not files already committed.

| Suggested filename | Evidence |
| --- | --- |
| `01-tablet-mount-installed.png` | Printed enclosure installed; crop surrounding household details |
| `02-reolink-integration.png` | Device and entity discovery; remove device identifiers and addresses |
| `03-dashboard-clock-and-controls.png` | Clock, forecast, status cards and controls; mask camera preview and household name |
| `04-wall-dashboard-fullscreen.png` | Final tablet view; mask feed, reflections, personal branding and local weather if identifying |

The originals remain private. Do not publish unredacted camera images, account identifiers, addresses, serial numbers, network details, or household reflections.

## Troubleshooting

| Symptom | Resolution / finding |
| --- | --- |
| Doorbell initially reported uninitialized | Completed initialization in Reolink client before integrating it with Home Assistant. |
| Initial live preview noticeably delayed | Verified go2rtc and TCP reachability; switched to a local browser with improved responsiveness. No exact transport cause was established. |
| Native clock displayed title but no time | Used a Markdown time template, then applied Card Mod styling. |
| No HACS custom integration directory | Used the newer built-in Marketplace rather than installing the legacy HACS component. |
| Browser and Home Assistant navigation consumed screen space | Enabled fullscreen browser presentation and used the tablet-only Kiosk Mode query parameter. |

## Security Considerations

- Maintain unique device credentials and protect Home Assistant configuration backups.
- Keep the tablet on a regular non-administrator Home Assistant account. Hiding menus is a presentation feature, not an access-control mechanism.
- Limit local streaming and device APIs to the appropriate trusted network. Do not expose the go2rtc listener or device APIs directly to the internet.
- Keep camera footage, household information, device identifiers, credentials, OAuth secrets, and actual IP addresses out of portfolio evidence.
- Review and update community frontend extensions; they are not equivalent to audited core integrations.
- Keep existing camera coverage until replacement cameras and recording have been validated.

## Lessons Learned

- Verify local streaming and network reachability before changing media transport or container networking.
- A compact, template-driven clock can work in a tablet browser even when a native card does not display correctly.
- A dedicated tablet account and device-specific Start URL avoid unnecessary changes to the administrator's navigation.
- Wall dashboard acceptance and surveillance recording acceptance are separate milestones.

## Next Steps

1. Confirm tablet power cable suitability and stable charging, then test cold-boot recovery and extended stream operation.
2. Install the doorbell permanently, reserve its network address, and test it in its final position.
3. Integrate the additional cameras as they arrive and expand the camera grid without excessive continuous streams.
4. Connect and verify local recording against the dedicated TrueNAS camera dataset; test retention, capacity, permissions, playback, and recovery.
5. The fullscreen doorbell popup has since been bench-tested and verified; see the [doorbell tablet automation runbook](Atlas-Doorbell-Tablet-Automation.md). Physical screen wake and long-duration stability remain pending.
6. Resume Nest Device Access enrollment when the fee is affordable; verify thermostat controls before adding them to the dashboard.

## References

- [Home Assistant Marketplace introduction](https://www.home-assistant.io/blog/2026/11/04/release-202611/)
- [Home Assistant Markdown card](https://www.home-assistant.io/dashboards/markdown/)
- [Card Mod](https://github.com/thomasloven/lovelace-card-mod)
- [Kiosk Mode](https://github.com/NemesisRE/kiosk-mode)
- [Project Atlas storage and surveillance quotas](../06-Storage/TrueNAS-Backup-and-Surveillance-Quotas.md)

## Suggested Git Commit

Save this runbook at `Documents/08-Monitoring/Atlas-Home-Wall-Dashboard.md`. Review and stage sanitized screenshot copies separately.

```bash
git add Documents/08-Monitoring/Atlas-Home-Wall-Dashboard.md
git commit -m "docs(monitoring): document Atlas Home wall dashboard milestone"
```
