# Helicopters

TelemFFB emulates helicopter force trim for both MSFS and X-Plane, and provides dedicated integrations for the Hype Performance Group (HPG) and FlyInside helicopters in MSFS.

## Helicopter Force Trim

TelemFFB emulates force trim for the cyclic in MSFS and X-Plane. To use it, set **Joystick Spring Mode** to **Hardware Force Trim**. Then bind a joystick button to **Force Trim Release Button**.

!!! note
    If you enable force trim, but do not set a button, you will see an error indication for the simulator. Until a button is set, the cyclic falls back to the no-spring behavior, so the aircraft stays controllable. The Trim Release button is **mandatory**, the Trim Reset button is **optional**.

![](images/msfs-xp-helicopters/force-trim-settings.png){ width="539px" height="166px" }

- **Cyclic Spring Gain**

    - Sets the spring gain force when FT is engaged

- **Force Trim Release Button**

    - Configures the button to be used as trim release

- **Force Trim Reset Button**

    - (Optional) Configure a button to reset the trim to center

- **Zero Trim with TR** (MSFS)

    - When enabled, TelemFFB sends `ROTOR_TRIM_RESET` to the sim when you press and release the trim release button. It is disabled by default, except for the HPG and SAS helicopters, which use this event as their trim release. On other aircraft, the event sets the sim's rotor trim to zero, which changes the flight path.

- **Trim Release Damper**

    - Enables a dampening effect when the FT button is pressed and held.

    - This is slightly different than a "dampening" effect. It uses a
      constant center-updating spring effect to apply the dampening
      force

- **Force Trim Switch Simvar**

    - When enabled, TelemFFB will watch the configured variable and
      enable/disable the hardware force trim based on the 0/1 state
      of said variable.

    - The variable can be an `L:Var`, a SimVar, or an MSFS 2024 input
      event written as `B:EVENT_NAME`. See
      [Input events](telem-overrides.md#input-events-b-variables) for
      how to find the name of a cockpit switch.

    - Some aircraft (like the Taog's Hangar UH-1) have a switch in the cockpit.
      The default profile for this aircraft already has the correct
      L:Var mapped.

    - You can use 3rd party software such as SPAD.neXt to use a
      hardware switch to toggle `L:TelemFFBHeliFT` for any
      aircraft. This will simulate having a FT enable/disable switch

The pedals have their own force trim, with release, reset, and trim buttons. See [Pedal Force Trim](effects-basic.md#pedal-force-trim).

## Cyclic Trim Following

[Trim following](msfs-xp-trim-following.md) works for helicopter cyclics too, in a much simpler form than the fixed-wing implementation. The same **Trim Following** setting and the same physical/virtual gains apply, but the data source and behavior differ:

- **What it reads.** Fixed-wing trim following reads the aileron and elevator trim positions. The helicopter cyclic path reads the **rotor trim** instead: in MSFS, the `ROTOR LATERAL TRIM PCT` and `ROTOR LONGITUDINAL TRIM PCT` SimVars; in X-Plane, the same roll and pitch trim datarefs the fixed-wing path uses.
- **What it does.** The trim values shift the cyclic's spring center, on top of wherever the force trim has placed it, scaled by the *physical* gains, and the *virtual* gains decide what fraction of that movement is passed to the simulator, exactly as for fixed wing.
- **What it lacks.** There is no calibrated trim curve for helicopters; the flat gains are the whole model, and the [Automatic Trim Calibration](msfs-xp-trim-calibration.md) tool does not apply.

Trim-following updates pause while you hold the force-trim release button. The force trim controls the cyclic center while you re-trim manually. On aircraft with a modeled cockpit force-trim switch, switching it off clears the trim offsets.

## Collective Spring Mode

If you fly with a VPforce-powered collective, the **Collective Spring Mode** setting (Basic Settings, collective device) selects how the collective behaves. The implementation is deliberately simple, with two modes:

![Collective Spring Mode selection showing the No Spring and Hardware Force Trim options](images/msfs-xp-helicopters/collective-spring-mode.png){ width="600px" }

- **No Spring** - no spring effect is applied. The collective moves freely, held only by whatever friction/damper forces your VPforce Configurator profile provides.

- **Hardware Force Trim** - a spring holds the collective at its trimmed position, emulating the friction-lock/force-trim behavior of a real collective:

    - Hold the **trim release button** to move the collective: the spring drops to a configurable damper level and the center follows your hand. Release the button and the collective locks at the new position.
    - The optional **trim reset button** returns the trim to the full-down position.
    - The optional **trim up / trim down buttons** step the trimmed position at a configurable rate without touching the collective.
    - The spring hold strength and the release damper level are configurable.

!!! important
    In Hardware Force Trim mode, the **trim release button is mandatory**: without one, the collective could never be moved against the locked spring, so TelemFFB raises an error until a button is configured.

!!! note
    Aircraft that model a cockpit force-trim switch can drive the hold via the force trim switch variable: while the switch is off, the spring follows the collective without locking.

## HPG Airbus Helicopters (MSFS Only)

In collaboration with HPG, this implementation in TelemFFB was developed as a true-to-life representation of piloting the Airbus H145 and H160 aircraft.

The VPforce Rhino will work with the AFCS and act as the auto trim motor does, slowly moving the joystick as required to keep the SEMAs within their range of travel. The Rhino is also integrated with the force trim release system and the "hands on" spring override detection system. Force trim for hand-flying is also supported.

Both the Cyclic and Collective axes (if you have a VPforce powered collective) are integrated with the AFCS. The Tail Rotor axis is also supported.

Excerpt from the [HPG H145 user guide](https://davux.com/docs/h145/AFCS.html#afcs-autoflight-system):

![](images/msfs-xp-helicopters/hpg-guide-excerpt.png){ width="624px" height="461px" }

As part of this implementation, there are certain requirements and recommended settings in the MSFS control bindings, the HPG Helicopter settings (iPad) and in TelemFFB.

!!! note
    Because of the unique aspects of this implementation, when either the H145 or H160 profiles are loaded, a series of aircraft specific `L:Vars` are subscribed to (via [Telemetry Overrides](telem-overrides.md) shipped in the default profiles). These `L:Vars` are part of the default profiles for the H145 and H160 aircraft. As such, it is important that if you load a livery that does not match the default profiles, that you **clone** from the existing default profile. If you simply create a new entry of type "HPGHelicopter", it will not work properly.

**VPForce Configurator Settings:**

1. You must ensure that there is enough spring force enabled in the profile to properly center the joystick
2. Joystick:

    - If the joystick sags away from center due to grip weight or low spring force:

        - use the 'balance springs' feature to counteract the grip weight
        - use the 'adaptive centering' feature to assist bringing the stick to center position when you are not holding it.
3. Collective & Pedals:

    - In order to properly emulate AFCS control, spring force MUST be enabled on both the collective and the pedals

**TelemFFB Settings:**

- Keep **Disable for this device** unchecked on the joystick and on a VPforce powered collective.

    - You must UNBIND the axes in MSFS

- **Spring Mode** must be **Force Trim**, the default for the HPG profiles.

    - Bind **Force Trim Release Button** under it

- **Cyclic**, under the Force Trim spring mode:

    - **Hands On Deadzone**
    - **Hands Off Deadzone**
    - The handle of each slider shows the live stick deviation. The **Hands On Deadzone** handle turns green while the deviation is above the deadzone. The **Hands Off Deadzone** handle turns green while the deviation is below it.
    - **Force Mode** replaces both deadzones; see [Force Mode](#force-mode-experimental).

    ![The hands deadzone sliders](images/msfs-xp-helicopters/live-deadzone-hpg.png){ width="823px" }

- **Pedals**, under the Force Trim spring mode:

    - **Feet On Deadzone**
    - **Feet Off Deadzone**
    - When **Trim Release Button** is bound, the button alone sets feet on and feet off. TelemFFB then hides the two deadzones.
- **Collective**

    - **Collective AP Spring Gain**
    - **Collective Dampening Gain**

**MSFS Settings**:

- Unbind your Cyclic axes (and Collective axis, if applicable) in MSFS to prevent conflicts with TelemFFB axis control — see [Axis Control & Spring Modes](msfs-xp-axis-spring.md).
- If using a VPforce powered Collective, bind a button on the collective to act as trim release. The binding in MSFS is `AUTOTHROTTLE DISCONNECT`.

**HPG H160/H145 Settings:**

Depending on the version of the helicopter you have installed, the tablet options may differ. Use the tablet settings below depending on what your tablet options look like.

Older Versions:

In the tablet settings inside the aircraft, the following must be configured for proper behavior:

- Cyclic:

    - Cyclic Control set to **'No Springs'**
    - Follow-Up trim set to **'OFF' **(you may need to temporarily
      enable Centering Springs to set this)

    - SAS Stability level

        - For the **H160**: between -80 and -60
        - For the **H145**: between -50 and -20
- Collective

    - SAS Stability level -100

Newer Versions:

Newer versions of the HPG helicopters have more options that assist with FFB implementations. You will want to set:

- Hands on Detection: **'None'**
- Cyclic Trim System: **'Hardware'**
- Cyclic Followup Trim: **'Both'**

![](images/msfs-xp-helicopters/hpg-tablet.png){ width="494px" height="635px" }

### Force Mode (Experimental)

Force Mode is an experimental hands on/off detection for the HPG Class aircraft. It needs Rhino firmware v1.0.18 or later. It is under the joystick's Force Trim spring mode. When you enable it, its settings replace the hands-on and hands-off deadzones.

![The Force Mode settings](images/msfs-xp-helicopters/force-mode.png){ width="847px" }

Force Mode reads the axis force output as a percentage of maximum. That shows whether your hands are on the controls more precisely than stick deflection alone.

Because the configurator Adaptive Recentering feature "forces" the stick as close to the exact center as possible, having it enabled typically results in a higher "standing force" reading. Because of this, it is recommended to **disable** the **Adaptive Recentering** feature in configurator when flying the HPG helicopters in Force Mode.

![](images/msfs-xp-helicopters/configurator-adaptive-recentering.png){ width="232px" height="180px" }

Rather than a hard hands-off threshold, it uses a time based hysteresis. This prevents flapping of hands on/off when passing through the center point.

- **Hands On Force Threshold:**

    - Recommended value of %3 or less
    - This value is indicative of the total force that would be achieved with full deflection of the stick.

- **Hands Off Hysteresis Time:**

    - Recommended value: 500ms
    - The time, in milliseconds, after hands-on has been triggered, that the force must be ***below*** the force threshold in order to trigger hands-off

- **Force Mode Debug Logging:**

    - Logs the hands on/off state on every simulation frame. Useful when fine tuning the threshold value

## FlyInside Helicopters (MSFS Only)

In collaboration with FlyInside, TelemFFB uses vibration variables from the flight model. ETL, VRS, and other buffeting and engine vibrations are not used. Instead there is a Vibration control under Mechanical/Airframe:

![](images/msfs-xp-helicopters/flyinside-vibration.png){ width="652px" height="67px" }

## FFB API Helicopters (MSFS Only)

The Helicopter FFB API is a standard set of L:vars that a helicopter add-on can publish for force feedback. The aircraft publishes the position of each trim actuator, the trim release state, and any loss of hydraulic assist. TelemFFB tells the aircraft which controls it drives. It also reports fly-through: you move a control away from its trim position without releasing the trim.

The Taog AS365 N2, AS365 F/N, HH65A, and HH65B ship with profiles on the **FFBApiHelicopter** class. They require the AS365 Dauphin / HH65 Dolphin package 1.2.0 or later.

- The spring holds each control at the trim position the aircraft publishes, and follows it as the aircraft trims. While the aircraft reports that a control's trim is released, the spring uses the **Trim Release Damper** gain.
- The aircraft controls trim, trim release, and beep trim. Bind them in MSFS. The class has no Spring Mode and no TelemFFB trim release button.
- When the aircraft reports a loss of hydraulic assist, TelemFFB plays it through the [Low Hydraulic Pressure Effect](effects-mechanical.md#low-hydraulic-pressure-effect-experimental). Enable that effect to feel it.
- The handles of **Fly Through Deadzone** and **Fly Through Release Deadzone** show the live deviation from the trim position. On a device with two axes, they show the larger of the two. The **Fly Through Deadzone** handle turns green while the deviation is above the deadzone. The **Fly Through Release Deadzone** handle turns green while the deviation is below it.
- A **Feet On Switch** bound on the pedals sets pedal fly-through in place of the deadzones.
- **Fly Through Force Mode** compares the fly-through deadzones with the device force, in place of the deviation from the trim position. It needs force telemetry, which only VPforce devices report. On another device, TelemFFB uses the deviation and shows an error.

![The fly-through deadzone sliders](images/msfs-xp-helicopters/live-fly-through-ffb-api.png){ width="830px" }

![The Fly Through Force Mode setting and its tooltip](images/msfs-xp-helicopters/ffb-api-force-mode.png){ width="507px" }

The settings are under **Basic Settings**; see [FFB API Spring Gains](effects-basic.md#ffb-api-spring-gains) and the sections after it.

![The Basic Settings of an FFBApiHelicopter joystick](images/msfs-xp-helicopters/ffb-api-settings.png){ width="650px" }

!!! important "Keep the profile's axis settings"
    The shipped profiles send the axes through the aircraft's own input events, so the aircraft applies its own control response. Do not change their custom axis settings. If the profile does not match the title of your livery, clone the profile. A new profile does not have the input events.

## X-Trident AW109 (X-Plane Only)

Developed in collaboration with X-Trident, this implementation integrates all four axes with the AW109's AFCS. The cyclic follows the autopilot's trim commands. The collective follows the AFCS in the vertical modes. The pedals track the anti-torque requirement as power and airspeed change. All three controls have force trim release, through the aircraft's own trim release bindings.

!!! warning "Map your controls in the sim"
    Unlike other TelemFFB helicopter implementations, the AW109 does not accept external axis control. TelemFFB checks **Disable for this device** by default for this class. Keep it checked, and map your cyclic, collective, and pedal axes in X-Plane as normal. TelemFFB moves the physical controls, and X-Plane reads them.

**Aircraft settings (Controls page):**

The AW109's own settings page must be configured to match the TelemFFB integration. The highlighted items are the ones that matter:

![](images/msfs-xp-helicopters/xaw109-sim-settings.png){ width="700px" }

- **Servo motors** must be **On**, and beneath the slider:

    - **Cyclic** and **Pedals** must be *checked*; this makes the aircraft publish its servo commands for those axes
    - **Collective** must be *unchecked*; TelemFFB drives the physical collective itself; enabling the aircraft's collective servo as well will cause the two to fight

- **Non centering cyclic** must be *checked* when using a Rhino joystick
- **Non centering pedals** must be *unchecked* when using VPforce FFB pedals; that mode exists for passive, non-centering pedal hardware and works against actively driven pedals
- Set **Coll. FT rel. mode** to **Command**, and bind the collective's trim release button in X-Plane.

    - Or set it to **Follow cyclic**. The cyclic's trim release then also releases the collective.

- Set **Pedals FT rel. mode** to **Command** if your pedals have foot switches, and bind the switches in X-Plane. Otherwise, set it to **Follow cyclic**.

- **Input gain** of **7.0** on pitch, roll, and yaw is recommended for responsive handling with FFB controls

**TelemFFB settings:**

- TelemFFB reads the trim release of each control from the aircraft. Bind the cyclic, collective, and pedal trim release buttons in X-Plane only. TelemFFB has no trim release or trim buttons for this class.

!!! note "About the pedal following"
    The aircraft itself only publishes yaw servo commands when its internal trim demand exceeds the certified thresholds which, in normal flight, is rare. To deliver the pedal activity a real AW109 exhibits, TelemFFB **models the parallel trim actuator** from the aircraft's underlying trim data. It is an approximation built to work around the limited yaw telemetry the aircraft exports

- The pedal settings are under the Force Trim spring mode of the pedals instance:

    - **Pedal Spring Gain** - the strength of the pedal spring
    - **AFCS Threshold** - how much trim demand accumulates before the pedals move. The default (0.15) gives active, realistic pedals; raising it toward 0.6 reproduces the certified-simulator behavior where the pedals rarely move
    - **AFCS Response Rate** - how quickly the pedals move when they do

!!! note
    With your feet on the pedals and the pedal trim released, you control yaw. The AFCS stops driving the pedals. The real aircraft works the same way. Pilots fly it with their feet on the pedals below about 60 knots.
