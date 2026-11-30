# Setup Guide

From batteries to a model that drives straight, then recipes for bashers, trail trucks and
crawlers.

![Setup checklist](images/checklist.svg)

## 1. Batteries

Four new **AA alkaline** cells in the base. Switch on: the LED should be **solid green**. Medium red
flashing means weak or wrongly fitted batteries. Traxxas says not to use rechargeable AAs: four
NiMH cells give 4.8 V instead of 6 V. The LED shows the transmitter's batteries, not the model's.

## 2. Binding

Your kit comes bound. To bind another receiver, or after replacing one:

![Binding](images/binding.svg)

1. Receiver powered at **4.8–6.0 V**, within **5 ft (1.5 m)** of the transmitter.
2. **Hold SET** and switch the transmitter on. LED flashes **slow red**. Let go of SET.
3. **Hold the receiver's LINK button** and switch the model on. Let go.
4. Both LEDs go **solid green**: bound. Check steering and throttle before driving.

The transmitter now remembers this receiver and its settings (model memory). If the model came with
a different Traxxas radio, set its servo directions afterwards (step 5).

## 3. Pair the Traxxas Link app (needs the 6511 module)

1. Switch the transmitter on and open **Traxxas Link** on your phone (App Store or Google Play).
2. **Garage → Wireless Module**.
3. Press the module's button: its blue LED blinks.
4. Within 10 seconds, tap **Press here to search for Traxxas Link Wireless Module**.
5. The module's LED goes solid blue. From then on they connect on their own.

Then choose **your model** on the app's home screen. That sets servo directions and loads its TSM
tuning into the 6533.

## 4. Directions, trim and end points

1. **Directions:** wheel right → wheels turn right; trigger pulled → forward. If not, Channel Setup →
   the channel → **Servo Reversing**, or use the app.
2. **Trim:** turn **TSM fully off** first. Centre the trim knob, then trim so the car runs straight.
   If the trim runs out, centre it and refit the servo horn a spline over.
3. **Sub-trim:** for a final centre when trim at zero isn't quite right (trim knob on zero first).
4. **End points:** set steering left and right to just before the steering stops or the servo strains.
   That's kinder to the servo and the steering parts. The dual-rate (Steering %) never goes past
   them.
5. Put the Multi-Function knob back where you want it (12 o'clock for TSM).

## 5. Calibrate the ESC

An electronic speed control has to learn the TQi's neutral, full throttle and full brake. Follow
your ESC's instructions (for Traxxas ESCs, the model's manual). Do this **after** setting throttle
trim/sub-trim and end points, and again whenever you change them.

## 6. Range test

Before each run, have someone hold the model and walk away to the farthest point you'll drive.
Check it still answers properly. Don't drive if anything's off. At 60 mph a car covers 88 ft a
second, so stand in the middle of the area rather than at one end.

## Recipes

### Basher or racer (TSM model)

| Setting | Suggestion |
|---|---|
| Knob | **TSM**, 12 o'clock; more on loose or slippery ground, less to slide |
| Steering % | 100 %; reduce on high-grip surfaces or ovals |
| Steering expo | 0–20 % for high-speed, sweeping driving |
| End points | Set to the steering stops |
| When done | Optional: **Knob Disabled** to lock it |

### Trail and scale (TRX-4, TRX-6 or similar)

| Setting | Suggestion |
|---|---|
| Radio | **4-channel** TQi (6507R/6530) for shift and lockers |
| CH3 rocker | High/Low |
| CH4/5 switch | Lockers: open on the trail, front then both on hard sections |
| Knob | **Cruise control** (TRX default) for long trails, or Throttle Sensitivity |
| Throttle expo | A little (10–25 %) for smooth starts |
| Braking % | Lower for gentle stops on loose descents |
| TSM | Off |

### Crawling

| Setting | Suggestion |
|---|---|
| Steering | Linear (expo 0), **100 %**, end points right up to the stops: you want every degree |
| Throttle expo | **More** (25–50 %) to spread the first part of the trigger for fine creeping |
| Knob | Throttle Sensitivity while you tune, then **Knob Disabled** |
| TSM | **Off** |
| Drag brake | An **ESC** setting, not the radio. Crawlers usually want strong (80–100 %) drag brake so the truck holds on a slope |
| Lockers | Both locked; low gear |

Big Squid RC's TRX-4 build runs the gearbox and both locker servos together on CH3 (low = locked,
high = open, with a servo reverser for one diff) and puts the Castle ESC's auxiliary lead there too.
In low gear the ESC uses 100 % drag brake with instant reverse; in high gear, 80 % with
forward-brake-reverse. CH4 drives a light switch, and CH5 is free for a winch. See
[mods](firmware-and-mods.md#channel-ideas-for-scale-trucks).

![Crawler channel map](images/channel-map.svg)

These recipe values are general RC practice, not Traxxas figures: adjust to your truck.

## Non-Traxxas models

The TQi works with any standard servo and ESC. Set servo directions, end points and Electric/Nitro
mode from the menu by hand. TSM needs a 6533 and works best with a Traxxas model profile.

## Sources

- Traxxas, [TQi 6507R/6509R owner's manual (PDF)](https://cdn.shopify.com/s/files/1/0053/8932/0263/files/6507r6509rmanual.pdf)
- Traxxas, [6533 TSM receiver instructions (PDF)](https://cdn.shopify.com/s/files/1/0424/5104/2453/files/KC2280-R03-6533-TQi2.4GHz-TSM_RX-Instructions_-_EN.pdf)
- Traxxas, [Exploring the premium features built into every TQi radio system](https://traxxas.com/news/how-to-become-tqi-power-user)
- Big Squid RC, [Losing grip: transforming the TRX-4 transmitter functions](https://bigsquidrc.com/losing-grip-transforming-the-trx-4-transmitter-functions) (2022)
