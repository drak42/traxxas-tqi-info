# Receivers for the TQi

Any TQi transmitter binds to the receivers below, but only the 5-channel **6518** and **6533** get
everything: telemetry, Traxxas Link Model Memory and (6533 only) TSM.

![Receiver compatibility](images/receiver-compat.svg)

## Comparison

| Receiver | Channels | Telemetry | TSM | Model memory | Comes with |
|---|---|---|---|---|---|
| **6533** (TQi, second generation) | 5 | ✅ | ✅ | ✅ | 6507R/6509R kits and TSM models |
| **6518** (TQi, first generation) | 5 | ✅ | — | ✅ | 6507/6508/6509 kits |
| **6519** (TQ, third generation) | 3 | — | — | — | The red-logo TQ radio |
| **2218X** (TQ 2.4 GHz) | — | — | — | — | Older TQ radios |
| 2217 (original "grey case") | — | — | — | — | **Only** works with its own grey-case transmitter |

The **6533** is about 13.6 g with a 108 mm lead. It has a **LINK** button, a status LED, a **V/T**
port (voltage/temperature sensor), an **RPM** port, and an **expansion** port for the 6550X Telemetry
Expander. Traxxas's own figures for the 6533X variant are 6 V input and 50 mA draw.

## What each feature needs

| Feature | Needs |
|---|---|
| Steering and throttle | Any TQi + any receiver above (except the 2217) |
| Model memory | TQi + 6518 or 6533 |
| **TSM** (stability) | TQi with the Multi-Function knob + **6533**. To load the right TSM tuning for your model: the **6511** Link Wireless Module and the app |
| Telemetry | TQi + 6518/6533 + 6511 module + Traxxas Link app + sensors |
| GPS speed, more sensors | 6550X Telemetry Expander in the 6533's expansion port |
| Shift and T-Locks (TRX-4/TRX-6) | 4-channel TQi + 5-channel receiver |

## TSM (Traxxas Stability Management)

TSM uses sensors in the 6533 to keep a car straight under full throttle and braking on loose or
slippery ground, and to help in fast corners. It switches itself off in reverse.

- **12 o'clock** on the knob is Traxxas's recommended setting. Clockwise adds help, anticlockwise
  reduces it, and **fully anticlockwise turns it off**.
- Turn TSM **fully off before adjusting steering trim**.
- More TSM on loose dirt, smooth concrete, ice or snow; less on grippier surfaces if you want the car
  to slide.
- Without the Link module, TSM still works but isn't tuned for your model, which can feel odd. Turn
  it down or off if so.
- For **crawling**, leave it off (or reassign the knob). A crawler gains nothing from yaw correction
  at walking speed. The TRX-4 and TRX-6 put **cruise control** on the knob instead.

## Fitting a receiver

- Fit it **label up**, the same way round as the original, with double-sided foam tape inside the
  receiver box. Keep the box sealed as your model's manual shows.
- **Antenna:** don't cut, kink or coil it. Run it up the antenna tube, as straight and high as you
  can. It doesn't need to come out of the body.
- **Power: 4.8–6.0 V.** Feed the receiver from the ESC's BEC, or an external BEC, at 6 V or less.
  Big Squid RC set a Castle ESC's BEC to 7.5 V for a high-voltage servo and **killed their TQi
  receiver**: it ran hot, then showed solid red and didn't respond. Run a high-voltage servo from a
  separate BEC, not through the receiver.

## Sources

- Traxxas, [TQi compatibility guide](https://traxxas.com/support/Traxxas-TQi-Compatibility-Guide)
- Traxxas, [6533 TSM receiver instructions (PDF)](https://cdn.shopify.com/s/files/1/0424/5104/2453/files/KC2280-R03-6533-TQi2.4GHz-TSM_RX-Instructions_-_EN.pdf)
- Traxxas, [TQi 6507R/6509R owner's manual (PDF)](https://cdn.shopify.com/s/files/1/0053/8932/0263/files/6507r6509rmanual.pdf)
- Big Squid RC, [Losing grip: watch what the receiver receives](https://bigsquidrc.com/losing-grip-watch-what-the-receiver-receives) (2022)
- RC Superstore, [6533 listing](https://www.rcsuperstore.com/traxxas-tqi-2-4ghz-5-channel-micro-receiver-with-telemetry-and-tsm); Traxxas [6533X](https://manuals.plus/asin/B0DYR6FXMS) figures
