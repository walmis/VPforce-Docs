# Basic Settings

The settings that define how your controls fundamentally feel (the spring model, force trim, axis control, and per-aircraft basics) in the order they appear under the **Basic Settings** section of the Settings tab. The badge lines and sub-setting tables are generated from the application's settings catalog, so they always match the app.

## Class

<!-- telemffb-effect name=type -->

The aircraft class: PropellerAircraft, TurbopropAircraft, JetAircraft, GliderAircraft, Helicopter, or a special class such as HPGHelicopter (choices depend on the simulator). The class decides which class defaults apply and which spring modes and effects are offered; see [How Settings Work](settings-model.md).

## Spring Mode

<!-- telemffb-effect name=spring_mode part=badges -->

The master selector for how the centering spring behaves. The available modes depend on the simulator, aircraft class, and device; an MSFS fixed-wing joystick offers different modes than DCS helicopter pedals or a collective. Each mode reveals its own sub-settings, listed below by mode.

- For **MSFS/X-Plane**, the spring modes are the core of the FFB implementation; see [Axis Control & Spring Modes](msfs-xp-axis-spring.md).
- For **DCS**, the default joystick mode is **None (Game Managed)**. While the [DirectInput Tap](dinput-tap.md) is enabled for DCS, it is **Game Managed (DirectInput Tap)**. The [DCS guide](sim-dcs.md#joystick-spring-mode) describes the other modes, including the [pedal modes](sim-dcs.md#pedal-spring-mode).
- For a **collective**, the modes are *No Spring* and *Hardware Force Trim*; see [Collective Spring Mode](msfs-xp-helicopters.md#collective-spring-mode).
- **Advanced Dynamic** is configured through its own curve editor; see [Advanced Spring & G-Force Curves](spring-curves.md). The curves can also [follow a telemetry item](spring-curves.md#driving-the-curves-from-a-telemetry-item) in place of airspeed.
- **Force Trim** (helicopters and gliders) holds the stick where you release the trim button; see [Helicopter Force Trim](msfs-xp-helicopters.md#helicopter-force-trim). Many gliders have a lever-actuated trim system that works the same way, which is why the aileron/elevator force-trim options exist for gliders too.
- **MOZA Force Sensing** appears only for a MOZA AB9 base connected through DirectLink. See [Force Sensing Mode](https://directlink.flyfrisby.com/docs/devices/moza-ab6-ab9#force-sensing-mode-ab9) in the DirectLink documentation.

<!-- telemffb-effect name=spring_mode part=table -->

## Disable Collective Spring

<!-- telemffb-effect name=force_disable_collective_gain -->

When flying a fixed-wing aircraft with a collective connected, TelemFFB normally zeroes the collective's spring gain (a fixed-wing throttle has no centering spring). This option disables that behavior.

## Trim Wheel Buttons

<!-- telemffb-effect name=trimwheel_use_master_buttons -->

<!-- telemffb-effect name=trimwheel_elev_dn_button -->

<!-- telemffb-effect name=trimwheel_elev_up_button -->

For a VPforce trim wheel device: use button inputs from the master device (or the wheel itself), and bind the nose-down / nose-up trim buttons.

## Trim Workaround

<!-- telemffb-effect name=trim_workaround -->

Some DCS modules (AV-8B, MiG-19) do not implement native FFB trim following. This workaround mimics it by moving the physical joystick with the trim.

## Pedal Force Trim

Pedal force trim is available for helicopters in DCS, MSFS, and X-Plane. To use it, set **Pedal Spring Mode** to **Hardware Force Trim** on the pedals instance. A spring then holds the pedals at their trimmed position.

![The pedal force trim settings](images/msfs-xp-helicopters/pedal-force-trim.png){ width="650px" }

- **Trim Release Button** - While you hold this button, the pedals move freely. When you let go, the spring holds the pedals where they are.
- **Trim Reset Button** - Moves the trimmed position back to center.
- **Trim ⇦** and **Trim ⇨** - While you hold one of these buttons, the trimmed position moves to the left or to the right. They work like a beep trim switch, so you can trim in small steps.
- **Trim Slew Rate** - How fast **Trim ⇦** and **Trim ⇨** move the pedals. At the default of 200, the pedals take about 20 seconds to move from center to full travel. At 1000, they take about 4 seconds.
- **Pedal Spring Gain** - The strength of the spring, as a percent of the spring setting in VPforce Configurator.
- **Use buttons from master device** - Reads the trim buttons from the master device, usually your joystick, instead of from the pedals.
    - This option is no longer required. TelemFFB can read the button events of the other managed devices automatically, and of any game controller through the [Button Devices](configuration.md#button-devices-tab) settings. TelemFFB keeps the option so that older configurations still work.
- **Trim Release Damper** - Adds resistance while you hold **Trim Release Button**, so the pedals do not move too freely.

The HPG helicopters and the X-Trident AW109 have their own pedal trim logic, so they do not show **Trim ⇦**, **Trim ⇨**, and **Trim Slew Rate**. See [HPG Airbus Helicopters](msfs-xp-helicopters.md#hpg-airbus-helicopters-msfs-only) and [X-Trident AW109](msfs-xp-helicopters.md#x-trident-aw109-x-plane-only).

## IL2 Shake Master

<!-- telemffb-effect name=il2_shake_master part=badges -->

IL-2 implements its own basic FFB shake effects in-game. The Shake Master group replaces them with TelemFFB's more configurable versions: buffeting, runway rumble, and weapons effects, each individually adjustable. When using these, set the in-game "Shaking" intensity to 0; see the [IL-2 guide](sim-il2.md).

<!-- telemffb-effect name=il2_shake_master part=table -->

!!! note
    IL-2 provides a single combined buffeting channel (stall, gear, and so on share one intensity), a limitation of the IL-2 telemetry, not of TelemFFB. The *Dynamic Gunfire Mode* reads shell mass and velocity from telemetry, so lighter, faster-firing guns feel quicker and sharper than heavy cannon.

## Axis Control

<!-- telemffb-effect name=axis_control_group part=badges -->

MSFS/X-Plane only: TelemFFB is the source of the axis positions the simulator receives, the foundation for the spring modes, trim following, and autopilot following. It is always active. **Disable for this device** turns it off for one device, for an aircraft whose own systems should keep that axis. The family includes the axis scales and custom axis variables.

!!! important
    For MSFS you must **unbind the device's axes in the sim** (or other simconnect software such as SPAD.neXt). See [Axis Control & Spring Modes](msfs-xp-axis-spring.md).

<!-- telemffb-effect name=axis_control_group part=table -->

## Collective AP Spring Gain / Dampening

<!-- telemffb-effect name=collective_ap_spring_gain -->

HPG helicopters: the spring strength applied to the collective while the AFCS/autopilot commands it. See [HPG Airbus Helicopters](msfs-xp-helicopters.md#hpg-airbus-helicopters-msfs-only).

## FFB API Spring Gains

<!-- telemffb-effect name=ffb_api_cyclic_spring_gain -->

<!-- telemffb-effect name=ffb_api_collective_spring_gain -->

<!-- telemffb-effect name=ffb_api_pedal_spring_gain -->

The FFBApiHelicopter class is for an MSFS helicopter that publishes the Helicopter FFB API, such as the Taog AS365 and HH65. See [FFB API Helicopters](msfs-xp-helicopters.md#ffb-api-helicopters-msfs-only). The aircraft publishes the position of each trim actuator, and the spring holds the control at that position. These gains set how firmly the spring holds. They replace the Spring Mode settings, which this class does not have. The pedal gain is 0 by default, the same as the default MSFS helicopter. The collective gain also holds the lever when the aircraft has no collective trim system.

## FFB API Trim Release Damper

<!-- telemffb-effect name=ffb_api_tr_spring_gain -->

This is the spring gain while the aircraft reports that a control's trim is released. A low value damps the control while you move it to a new position.

## FFB API Fly-Through Deadzones

<!-- telemffb-effect name=ffb_api_fly_through_deadzone -->

<!-- telemffb-effect name=ffb_api_fly_through_release_deadzone -->

Fly-through is moving a control away from its trim position without releasing the trim. TelemFFB reports it to the aircraft for each axis. Fly-through starts past **Fly Through Deadzone** and clears below **Fly Through Release Deadzone**, so set the release value lower. Both are a percent of axis travel, or of device force with **Fly Through Force Mode** enabled.

## FFB API Options

<!-- telemffb-effect name=ffb_api_fly_through_force_mode -->

<!-- telemffb-effect name=ffb_api_individual_fly_through -->

<!-- telemffb-effect name=ffb_api_invert_cyclic_pitch -->

<!-- telemffb-effect name=ffb_api_invert_cyclic_roll -->

<!-- telemffb-effect name=ffb_api_invert_collective -->

<!-- telemffb-effect name=ffb_api_invert_pedals -->

<!-- telemffb-effect name=ffb_api_feet_on_button -->

These settings are in the **FFB API Options** group. **Fly Through Force Mode** needs force telemetry, which only VPforce devices report. Disable **Per-Axis Fly Through** on a cyclic that cannot separate pitch from roll cleanly. The inversions correct an aircraft whose published trim moves the spring center the wrong way. **Invert Collective Trim** is enabled by default, because the API and TelemFFB measure collective travel in opposite directions. A bound **Feet On Switch** replaces the fly-through deadzones for the pedals.

## HPG Pedal Spring Gain

<!-- telemffb-effect name=hpg_pedal_spring_gain -->

HPG helicopters: the pedal spring gain used by the AFCS integration, as a percent of the Configurator spring value.

## Trim Following and Autopilot Following

<!-- telemffb-effect name=trim_following -->

<!-- telemffb-effect name=ap_following -->

MSFS/X-Plane: the physical controls move with the simulator's trim and autopilot. **Autopilot Following** can be enabled only while **Trim Following** is enabled. Both need Axis Control, so they are unavailable on a device with **Disable for this device** checked.

- Trim following and its gains: [Trim & Autopilot Following](msfs-xp-trim-following.md)
- Following the autopilot through an aircraft's own variables, and disconnecting it by overriding: [Custom Follow Variables](msfs-xp-trim-following.md#custom-follow-variables-msfs) and [Disconnect Autopilot on Override](msfs-xp-trim-following.md#disconnect-autopilot-on-override-msfs)
- The calibrated trim curve: [Automatic Trim Calibration](msfs-xp-trim-calibration.md)

## Co-Pilot/RIO Spring Override { #co-pilot-rio-spring-override }

<!-- telemffb-effect name=cp_spr_override_enabled part=badges -->

DCS multi-crew: temporarily overrides the joystick spring gain when you occupy a seat other than the pilot's, so the stick is not fighting you while you work the back seat. Optionally active only while a configured button is held.

<!-- telemffb-effect name=cp_spr_override_enabled part=table -->

## Autopilot Deadzone

<!-- telemffb-effect name=ap_active_deadzone_enabled part=badges -->

DCS: Prevents small FFB stick movements from feeding back into the AP control loop and causing false disconnects or oscillation.

- **VPforce**: Applies a firmware deadzone while the autopilot is engaged
- **DirectLink device**:  While the autopilot is engaged, the device axis is sent through the DCS plugin and the input is masked within the deadzone area 

Supported on a limited set of modules; see [Autopilot Oscillation with FFB](sim-dcs.md#autopilot-oscillation-with-ffb).

<!-- telemffb-effect name=ap_active_deadzone_enabled part=table -->
