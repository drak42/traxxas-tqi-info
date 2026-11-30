# Traxxas Link, Firmware and Modifications

## Traxxas Link app

With the **6511 Traxxas Link Wireless Module** (fitted to the 6507R, a plug-in for the other TQi
transmitters) the free Traxxas Link app (iOS and Android) becomes the TQi's screen.

| Screen | What it does |
|---|---|
| **Home** | Pick your model: loads its servo directions and TSM tuning |
| **Drive Effects** | Sliders for TSM, steering and throttle sensitivity, steering %, braking %, throttle trim; save named profiles |
| **Garage** | Bind receivers, name models, lock memories, reverse servos, set up telemetry sensors and Pro Scale lights |
| **Dashboard** | Live speed, battery voltage, RPM and temperature, with warning thresholds, max/min/average logs and recording with sound |
| **Inclinometers** | Roll and pitch with warning angles (useful for crawling) |

The first-generation **6507** used a **docking base** that held an iPhone or iPod touch instead. It
also charged the device, and took the #3037 NiMH pack with the #6545 charger.

## Firmware

Traxxas doesn't publish firmware files to flash yourself, as DumboRC does. What the app does
is **load model-specific software** (the TSM tuning for your model) into the 6533
receiver when you choose a model.

To find the firmware versions (the **FVIN**, which Traxxas support may ask for): app → **Support →
About**. The FVIN is the first number of the *TQi Transmitter Subsystem* and *TSM Receiver
Subsystem* versions.

Traxxas runs a **Power-Up Program** for trading an older radio (such as the grey-case 2217 system)
towards a current TQi.

## Official add-ons

| Part # | What it is |
|---|---|
| **6511** | Traxxas Link Wireless Module (Bluetooth): app control, telemetry, model profiles |
| **6532** | Phone mount for the transmitter |
| **6550X** | Telemetry Expander: GPS speed and six more sensor ports |
| — | Voltage/temperature and RPM sensors for the 6533's V/T and RPM ports (some models have them fitted, others read them from the ESC) |
| **6533** | Spare or upgrade receiver: TSM, telemetry, model memory |

## Modifications and upgrades

### Channel ideas for scale trucks

A 4-channel TQi with a 6533 gives five outputs. One worked example, from Big Squid RC's TRX-4
Bronco build:

| Channel | Use |
|---|---|
| CH1 | Steering: high-torque servo powered from an **external BEC** (the ESC's BEC couldn't supply it) |
| CH2 | Throttle (Castle Mamba Micro X) |
| CH3 | Gearbox servo + both locker servos on a Y-lead (servo reverser on one), plus the ESC's aux lead to switch drag-brake modes with the gear |
| CH4 | Two-output electronic switch for lights: off → bumper → rock lights → all |
| CH5 | Winch controller |

### Practical upgrades

- **External BEC for big servos.** Keep the receiver at 6 V or less. Put the servo on its own BEC and
  only the signal lead on the receiver.
- **Servo brace** for steering servos that don't fit the stock mount.
- **Lights:** the Traxxas light power module wants about 7.4 V through a BEC; on the receiver's
  5.5 V only some lights worked in Big Squid's build.
- **Antenna:** keep the receiver antenna in its tube, and never cut it. Range problems are nearly
  always a kinked, cut or coiled antenna, weak batteries or a receiver low on voltage.

### What isn't worth doing

- **Rechargeable AAs:** Traxxas advises against them (4.8 V instead of 6 V). If you do use them,
  watch the low-battery LED closely.
- **Opening the transmitter:** voids the warranty, and there are no well-known internal mods for the
  TQi.

## Sources

- Traxxas, [TQi 6507R/6509R owner's manual (PDF)](https://cdn.shopify.com/s/files/1/0053/8932/0263/files/6507r6509rmanual.pdf)
- Traxxas, [TQi 6507/6508/6509 owner's manual (PDF)](https://cdn.shopify.com/s/files/1/0053/8932/0263/files/650765086509manual.pdf)
- Traxxas, [TQi compatibility guide](https://traxxas.com/support/Traxxas-TQi-Compatibility-Guide)
- Traxxas, [Exploring the premium features built into every TQi radio system](https://traxxas.com/news/how-to-become-tqi-power-user)
- Big Squid RC, [Transforming the TRX-4 transmitter functions](https://bigsquidrc.com/losing-grip-transforming-the-trx-4-transmitter-functions) and [Watch what the receiver receives](https://bigsquidrc.com/losing-grip-watch-what-the-receiver-receives)
