# Atlas Home — Doorbell-Triggered Tablet Display

**Date:** December 29, 2026  
**Status:** Bench-tested and verified.  
**Related runbook:** [Atlas Home wall dashboard](Atlas-Home-Wall-Dashboard.md).

## Purpose

Automatically enlarge the front-door live camera feed on the wall tablet when the physical doorbell is pressed, then return to the normal dashboard. The physical Reolink chime provides the audible alert; the Reolink mobile app provides the verified phone notification.

## Scope and prerequisites

- Home Assistant Container on the Project Atlas Ubuntu Docker VM.
- Initialized Reolink PoE doorbell and physical chime.
- Working Atlas Home dashboard in Fully Kiosk Browser.
- Browser Mod community integration (`thomasloven/hass-browser_mod`).
- Separate regular-user tablet login and administrator access on a different browser.
- Existing Reolink visitor binary sensor and fluent camera entity.

## Architecture

```mermaid
flowchart LR
    Button["Doorbell press"] --> Chime["Physical chime"]
    Button --> App["Reolink mobile notification"]
    Button --> HA["HA visitor sensor"]
    HA --> Auto["State-triggered automation"]
    Auto --> Browser["Browser Mod: tablet only"]
    Browser --> Popup["Live camera popup"]
    Popup -->|30 seconds| Dashboard["Normal wall dashboard"]
```

## Implementation

1. Install Browser Mod from Home Assistant Marketplace and verify that its browser panel loads.
2. In Fully Kiosk Browser, temporarily change the Start URL to `http://<HA_HOST>:8123/browser-mod` (substitute the local host address). Reload the page.
3. The regular tablet user cannot change the Browser Mod registration options directly. From the administrator's Mac, open Browser Mod's integration settings and temporarily enable **Auto-register**. Confirm the tablet's browser ID appears in the registered list, then disable auto-registration. Keep the tablet as a non-administrator.
4. Restore the tablet's normal dashboard Start URL, including `?kiosk`. Keep the exact browser ID private in the local implementation.
5. From Developer Tools → Actions, test a popup directed only to the registered tablet browser.
6. After the popup works, create a separate automation using the Reolink visitor sensor's transition from off to on.

Example automation (all entity and browser identifiers are illustrative placeholders):

```yaml
alias: Atlas - Doorbell Tablet Popup
description: Enlarge the front door camera on the wall tablet.
triggers:
  - trigger: state
    entity_id: binary_sensor.front_door_visitor
    from: "off"
    to: "on"
conditions: []
actions:
  - action: browser_mod.popup
    data:
      browser_id:
        - <TABLET_BROWSER_ID>
      title: Someone is at the front door
      initial_style: fullscreen
      timeout: 30000
      content:
        type: picture-entity
        entity: camera.front_door_fluent
        camera_view: live
        fit_mode: contain
        show_name: false
        show_state: false
mode: single
```

Replace the example sensor, camera, and browser identifiers with the registered local values. The timeout is expressed in milliseconds. The existing physical chime does not need to be controlled by this automation.

## Verification

| Test | Result |
| --- | --- |
| Browser Mod panel loads | Verified |
| Tablet registered without granting administrator role | Verified |
| Manual fullscreen live popup | Verified on tablet |
| Physical doorbell press triggers fullscreen popup | Verified by hands-on test |
| Normal dashboard restored after timeout | Confirmed by user |
| Mobile notification received from Reolink app | Confirmed by user |
| Home Assistant Companion test push | Arrived with noticeable delay |
| Home Assistant Companion push on doorbell press | Not independently verified; native Reolink notification accepted for now |
| Cold-boot reconnection and screen wake while physically asleep | Not yet tested |

No additional subscription was required for the tested tablet popup. The Reolink mobile notification is separate from the Home Assistant automation.

### Evidence

Suggested repository location: `Documents/08-Monitoring/Photos/Atlas-Home/`.

- `05-browser-mod-registration.png`: sanitize browser IDs and account details.
- `06-doorbell-fullscreen-popup.png`: crop tablet and mask live camera content and personal reflections.

These are proposed sanitized filenames; no screenshots have been committed.

## Troubleshooting

- The tablet's non-admin account could not enable registration directly. Used the administrator-controlled auto-registration option instead and then turned it off.
- Target the tablet explicitly with its registered browser ID. An untargeted server popup can affect other registered browsers.
- If the device stops receiving popups, verify its active Browser Mod registration and whether the Fully Kiosk page is connected; confirm the browser ID still matches the automation.
- If the Home Assistant Companion notification duplicates the Reolink alert, disable the redundant Home Assistant phone automation rather than the tablet-only automation.

**Rollback:** Disable the doorbell tablet automation; the normal dashboard and existing Reolink chime and phone notifications remain independent. Remove Browser Mod through Marketplace if it becomes incompatible, after disabling dependent automations.

## Security considerations

Use a regular tablet account and restrict Browser Mod registration. Do not enable unnecessary tablet camera or microphone permissions. Do not publish browser IDs, private IP addresses, credentials, household footage, personal reflections or unredacted screenshots. The visual popup is not a security boundary.

## Lessons learned

A local state-triggered popup provides a focused doorbell experience without paid kiosk features. Testing the popup manually before connecting the physical trigger separated browser targeting problems from automation problems. Native Reolink phone alerts can coexist with locally controlled tablet presentation without adding redundant push notifications.

## Next steps

- Resume at Step 73: create a separate Atlas Mobile dashboard for the interior and exterior cameras. The wall panel will remain exterior-only; mobile dashboard creation is pending.
- Add future cameras only after they have been initialized and verified.
- Test tablet reconnection after a restart, long-duration live view, and power behavior.
- Enable selective exterior person detection alerts if desired; do not enable indiscriminate motion alerts until false positives are assessed.

## References

- [Browser Mod browser settings](https://github.com/thomasloven/hass-browser_mod/blob/master/documentation/browser-panel.md)
- [Browser Mod services](https://github.com/thomasloven/hass-browser_mod/blob/master/documentation/services.md)
- [Home Assistant state triggers](https://www.home-assistant.io/triggers/state/)

## Suggested Git commit

Place the runbook at `Documents/08-Monitoring/Atlas-Doorbell-Tablet-Automation.md`.

```bash
git add Documents/08-Monitoring/Atlas-Doorbell-Tablet-Automation.md
git commit -m "docs(monitoring): document verified doorbell tablet automation"
```
