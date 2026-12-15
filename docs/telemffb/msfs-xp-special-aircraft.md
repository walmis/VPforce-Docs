# Aircraft with Special Treatment

Several addon aircraft receive treatment beyond the standard aircraft classes. This takes one or more of three forms:

- A **dedicated aircraft class**: a deeper integration written specifically for that aircraft's systems (AFCS following, cockpit control locks, flight-model vibration data).
- **Class or profile defaults** tailored to the aircraft: spring modes, force trim, or non-standard axis variables pre-configured to match how the addon works.
- **[Telemetry overrides](telem-overrides.md)** in the shipped default profile: telemetry items re-sourced from the addon's custom variables, or additional items subscribed.

!!! important "A new profile for one of these aircraft"

    You may need a profile of your own, for example for a livery whose name the built-in match string does not fit. What the new profile needs depends on where the aircraft's special treatment lives:

    - **On the class.** The class carries its own code, its class defaults and its telemetry overrides. Select the class in the New Aircraft Wizard and the integration works.
    - **In the built-in profile.** Tuned settings and some telemetry overrides belong to one built-in profile. A new profile gets them only if you **clone it from that built-in profile**.

    The table says which applies. When in doubt, clone: a clone always carries everything. See [Aircraft Profiles](aircraft-profiles.md) for the wizard, and [Telemetry Overrides](telem-overrides.md#where-an-aircrafts-overrides-come-from) for how the tiers combine.

| Aircraft | Sim | Class | A new profile needs |
|---|---|---|---|
| [HPG Airbus H145 / H160](#hpg-airbus-h145-h160) | MSFS | `HPGHelicopter` | A clone. The wizard enforces it. |
| [FlyInside B206 / B47](#flyinside-b206-b47) | MSFS | `FlyInsideHelicopter` | A clone. The wizard enforces it. |
| [CowanSim fleet](#cowansim-helicopters) (10 models) | MSFS | `CowanSimHelicopter` | The class. Clone for the R66. |
| [Taog's Hangar H500C / OH6A](#taogs-hangar-h500c-oh6a) | MSFS | `TaogH500Helicopter` | The class |
| [Taog's Hangar UH-1H / Bell 205-A1B](#taogs-hangar-uh-1h-bell-205-a1b) | MSFS | `Helicopter` (standard) | A clone |
| [Simfocus Bell 407](#simfocus-bell-407) | MSFS | `SASHelicopter` | The class |
| [A2A Comanche (PA-24)](#a2a-comanche-pa-24) | MSFS | `PropellerAircraft` (standard) | A clone |
| [PMDG 737](#pmdg-737) (600, 700, 800, 900) | MSFS | `JetAircraft` (standard) | A clone |
| [X-Trident AW109SP](#x-trident-aw109sp) | X-Plane | `XAW109Helicopter` | The class |

For HPG and FlyInside, some of the variables differ between the aircraft of the class, so they stay in each built-in profile. The UH-1H, the Comanche and the 737 use a standard class, so everything special about them is in the profile.

## HPG Airbus H145 / H160

The deepest integration in TelemFFB, developed in collaboration with HPG: the stick works with the AFCS as the real auto-trim motor does, with force trim release, hands-on detection, and collective/pedal integration. The default profiles subscribe to a set of HPG SDK `L:Var`s (SEMA positions, AFCS state, trim release, hands-on) via telemetry overrides, and the class defaults set Hardware Force Trim spring mode on all axes.

Full setup requirements and settings are covered in [HPG Airbus Helicopters](msfs-xp-helicopters.md#hpg-airbus-helicopters-msfs-only).

## FlyInside B206 / B47

Developed in collaboration with FlyInside: instead of TelemFFB's synthesized buffeting and rumble, **vibration channels from the FlyInside flight model** drive the effects directly (the *Vibration* control under Mechanical/Airframe). The default profiles re-source the engine and rotor RPM (and, on the B206, the hydraulics state) from FlyInside's own variables, and the class defaults use the No Spring mode on all axes.

See [FlyInside Helicopters](msfs-xp-helicopters.md#flyinside-helicopters-msfs-only).

## CowanSim Helicopters

The entire CowanSim fleet has default profiles with the `CowanSimHelicopter` class: **206B3, 206L3, 222B, 222UT, 500E, H125, H130, R22, R66, and S-76C++**. (The H125 match pattern deliberately excludes the stock Asobo H125 variants.)

What's different: with Axis Control enabled, the cyclic positions are sent through **CowanSim's own axis variables** (`L:COWANSIM_CYCLIC_X_POSITION` / `L:COWANSIM_CYCLIC_Y_POSITION`) rather than the standard cyclic events, pre-configured via the Custom Axis Variables feature in the class defaults. The R66 profile also sets the [Custom Hydraulic Variable](effects-mechanical.md#custom-hydraulic-variable-msfs) to CowanSim's hydraulic switch, `L:CSR66_Hyd_Switch`. That setting belongs to the R66 profile, not to the class, so clone the built-in profile for a new R66, or set the variable yourself.

## Taog's Hangar H500C / OH6A

The `TaogH500Helicopter` class honors the aircraft's **cockpit control locks**: engaging the cyclic or collective friction lock (or the pedal lock) stops TelemFFB's axis-position sends for that control, so the locked control stays put in the sim no matter how the physical axis moves. Tail-rotor damage in the flight model also cuts pedal control. The lock states arrive via telemetry overrides on Taog's `L:Var`s, and the class defaults use the No Spring mode on all axes.

## Taog's Hangar UH-1H / Bell 205-A1B

These use the standard `Helicopter` class, but the default profiles wire the cockpit **force-trim switch** (`L:switchForceTrim`) to the [Force Trim Switch Simvar](msfs-xp-helicopters.md#helicopter-force-trim) feature: hardware force trim engages and disengages with the switch in the cockpit, as in the real aircraft.

## Simfocus Bell 407

The `SASHelicopter` class provides an SAS/AFCS integration in the HPG style: the stick slowly follows the SEMA actuator positions (subscribed via telemetry overrides), with hands-on detection so the AFCS yields while you fly. The class defaults set Hardware Force Trim on the cyclic and disable ordinary trim following; the AFCS integration moves the stick instead. Requires Axis Control with the cyclic axes unbound in MSFS.

The **Hands On Deadzone** and **Hands Off Deadzone** sliders work as they do for the HPG helicopters. Their handles show the live stick deviation and turn green as the deviation crosses each deadzone. See [HPG Airbus Helicopters](msfs-xp-helicopters.md#hpg-airbus-helicopters-msfs-only).

## A2A Comanche (PA-24)

A standard `PropellerAircraft`; the special treatment is entirely in the default profile. Its telemetry overrides re-source prop RPM, prop thrust and body accelerations from A2A's Accu-Sim variables, because the standard simvars read stale on this aircraft. The profile also reads the autopilot state from A2A's own variable through the [Custom Autopilot Variable](msfs-xp-trim-following.md#custom-autopilot-variable-msfs) setting. This is the [worked example](telem-overrides.md#a-worked-example) on the Telemetry Overrides page.

## PMDG 737

The PMDG 737-600, -700, -800 and -900 ship as `JetAircraft` profiles whose settings read the addon's own systems:

- The autopilot state comes from the CMD A annunciator (`L:switch_4021_73X`) through the [Custom Autopilot Variable](msfs-xp-trim-following.md#custom-autopilot-variable-msfs) setting, because PMDG's autopilot does not set the standard autopilot variable.
- Autopilot following reads the captain's control column and wheel (`L:yokes_Fore_Aft_capt` and `L:yokes_L_R_capt`) through the [Custom Follow Variables](msfs-xp-trim-following.md#custom-follow-variables-msfs), a transform of `x - 1` converts the 0.0, 2.0 range to the -1.0, +1.0 range expected by TelemFFB.

## X-Trident AW109SP

An X-Plane implementation via the `XAW109Helicopter` class, developed with input from the aircraft's developer: 4-axis AFCS integration (cyclic trim-rate control, force trim release, autopilot following), pedals that actively track the anti-torque requirement as power and airspeed change (a TelemFFB-side model of the parallel trim actuator, compensating for the limited yaw-servo telemetry the aircraft exports), and collective spring gain with force trim release, driven by a large set of AW109 datarefs subscribed through telemetry overrides. The class defaults set Hardware Force Trim spring mode on all axes.

Full setup requirements, including the aircraft's own Configurations page settings (which must match the integration), are covered in [X-Trident AW109](msfs-xp-helicopters.md#x-trident-aw109-x-plane-only).

!!! warning "Known issue"
    The aircraft does not honor the axis-override dataref nor properly accept external axis control: **map your controls in-game and leave Disable for this device checked in TelemFFB** on the joystick, the pedals and the collective (the class defaults check it).
