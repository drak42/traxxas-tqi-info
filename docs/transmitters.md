# TQi Transmitters

The **Traxxas TQi** is Traxxas's 2.4 GHz pistol-grip radio. It comes with most current Traxxas
models and is sold on its own. Every TQi has the same small set of controls: a steering wheel, a
throttle trigger, a steering trim knob, a **Multi-Function knob**, **MENU** and **SET** buttons, and
one red/green status LED that does all the talking. There's no screen on the transmitter. Its screen
is your phone, through the **Traxxas Link** app, once a Traxxas Link Wireless Module is fitted.

![TQi controls](images/transmitter-controls.svg)

## The line-up

| Part # | Channels | Traxxas Link | Comes with | Notes |
|---|---|---|---|---|
| **6507R** | 4 | Wireless Module **6511 fitted** | 6533 TSM receiver | Rocker switch (CH3) and 3-position switch (CH4) |
| **6509R** | 2 | Module ready (add 6511) | 6533 TSM receiver | 2-channel kit |
| **6528** | 2 | Module ready | Transmitter only | |
| **6529** | 3 | Module ready | Transmitter only | |
| **6529A** | 2 | Module ready | Transmitter only | Drag-racing version with **Trans Brake** |
| **6530** | 4 | Module ready | Transmitter only | Listed as discontinued by some shops |
| 6507 (first generation) | 4 | **Docking Base** (iPhone/iPod dock) | 6518 receiver | Older; Link app ran on a docked device |
| 6508 (first generation) | 4 | No | 6518 receiver | |
| 6509 (first generation) | 2 | No | 6518 receiver | |

Traxxas's own 2021 line-up lists the 6509 (2-ch) and 6507R (4-ch) as kits, and the 6528/6529/6529A/6530 as transmitters only.

**The 2-channel radio can't run a TRX-4's extras.** A 2-ch TQi bound to a TRX-4 or TRX-6 still
steers and drives, but the High/Low shift (CH3) and the T-Lock differentials (CH4/5) need a 4-ch
TQi.

## Specifications

| | |
|---|---|
| Frequency | 2.4 GHz (2414–2453 MHz) |
| Transmitter power | 13.36 dBm peak (6507R) |
| Transmitter batteries | 4 × AA **alkaline** (6 V). Traxxas says not to use rechargeable AAs (too little voltage). The first-generation docking base took the #3037 5-cell NiMH pack instead |
| Model memory | 30 receivers (Traxxas Link Model Memory) |
| Receiver power for binding | 4.8–6.0 V nominal, within 5 ft (1.5 m) |
| Failsafe | Throttle returns to its saved neutral when the signal is lost |
| Channels | 2, 3 or 4 on the transmitter; the 6533 receiver has 5 outputs |

## Controls and channels

| Control | Channel | What it does |
|---|---|---|
| Steering wheel | CH1 | Steering |
| Throttle trigger | CH2 | Throttle forward (pull), brake/reverse (push) |
| Steering trim knob (left) | — | Steering neutral. Always only steering trim |
| Multi-Function knob (right) | — | Whatever it's set to: TSM by default; **cruise control** on TRX-4/TRX-6 |
| Rocker switch (4-ch only) | CH3 | Shift (High/Low on TRX-4) |
| 3-position switch (4-ch only) | CH4 (and CH5) | T-Lock differentials: open, front locked, front and rear locked |
| MENU / SET | — | Programming (see below) and binding (hold SET at power-on) |

## The Multi-Function knob

The knob can be set to control one of these at a time:

| # | Setting | What it does |
|---|---|---|
| 1 | **Steering Sensitivity (expo)** | Knob fully left = linear. Turning it clockwise makes steering softer around centre and sharper near full lock |
| 2 | **Throttle Sensitivity (expo)** | The same for forward throttle. Brake/reverse stay linear |
| 3 | **Steering % (dual rate)** | Fully clockwise = full travel to the end point; turning left reduces throw (to zero at the stop) |
| 4 | **Braking %** | Brake strength; fully left removes braking altogether |
| 5 | **Throttle Trim** | Moves throttle neutral to stop brake drag or creep. Has Throttle Trim Seek (see below) |
| 6 | **Knob Disabled** | Locks the knob; the last value it set still applies |
| 7 | Torque Control | Only for the Funny Car (model 6907) |
| 8 | **TSM** | Traxxas Stability Management assistance. 12 o'clock = default, clockwise = more, fully left = off |

Settings made with the knob **stack**. If you set Steering % to 50 %, then reassign the knob to
Steering Sensitivity, the expo works on top of the 50 % throw. Disabling the knob keeps whatever it
last set, which makes it a **setting lock**.

**Throttle Trim Seek:** if the knob is throttle trim and it was moved while the transmitter was off
(or while driving another model), the transmitter ignores it and the LED flashes fast green. Turn
the knob either way until the LED stops: the model won't run away on a trim you didn't mean.

## Menu reference

Programming uses **MENU**, **SET** and the LED. The transmitter stays live while you program, so you
can try each change straight away.

![TQi menu tree](images/menu-map.svg)

| Button press | Action |
|---|---|
| Hold **MENU** ~3 s | Enter programming (green blinks once) |
| **MENU** | Move down to the next option (wraps to the top) |
| **SET** | Go into an option / choose it. **8 fast green** blinks = saved |
| **MENU + SET** together | Back one level |
| Hold **MENU** | Leave programming (settings are kept) |
| Hold **SET** | **Echo**: blinks out where you are in the tree, without changing anything |

The LED counts out your position: green blinks for the top level, red for the next, green for the
level below that. **8 fast red** means a SET that isn't allowed (such as deleting a locked model).

### The tree

1. **Multi-Function Knob** (1 green) → choose: Steering Sensitivity (1 red), Throttle Sensitivity
   (2), Steering % (3), Braking % (4), Throttle Trim (5), Knob Disabled (6), Torque Control (7),
   TSM (8).
2. **Channel Setup** (2 green) → Steering CH1 (1 green), Throttle CH2 (2), Shift CH3 (3)\*,
   Front T-Lock CH4 (4)\*, Rear T-Lock CH5 (5)\*. In each channel:
   1. **Servo Reversing** (1 red): SET reverses.
   2. **Sub-Trim** (2 red): set with the knob, SET saves.
   3. **End Points** (3 red): turn the wheel (or pull/push the trigger) to the end point you want and
      press SET, for each side. To go back to full throw, let go of the controls and press SET.
   4. **Reset End Points** (4 red): SET restores factory end points.
3. **Mode Selection** (3 green) → Electric (1 red) or Nitro (2 red).
4. **Traxxas-Link** (4 green) → **Model Locking** (1 green): Unlock (1 red), Lock (2), Unlock All
   (3); **Delete Model** (2 green): Confirm Deletion (1 red).

\* 4-channel transmitters only.

**Example: make the knob control Steering % (dual rate).** Switch on → hold MENU until green blinks
→ SET (red blinks once: Steering Sensitivity) → MENU twice (red blinks three times) → SET (8 fast
green) → hold MENU to drive.

## LED codes

![TQi LED codes](images/led-codes.svg)

| Transmitter LED | Meaning | What to do |
|---|---|---|
| Solid green | Normal driving | — |
| Slow red (0.5 s on/off) | Binding | See [binding](setup-guide.md#2-binding) |
| Fast green flashing | Throttle Trim Seek | Turn the knob until it stops |
| Medium red (0.25 s on/off) | **Low battery** | Stop driving, fit new AAs |
| Fast red (0.125 s on/off) | Link failure / error | Switch both off and on; check range, batteries and antenna |
| Counts out green/red, then pauses | Menu position | See the menu tree |
| 8 fast green | Setting saved | — |
| 8 fast red | SET not allowed | e.g. deleting a locked model |

| Receiver LED | Meaning |
|---|---|
| Solid green | Normal driving |
| Slow red | Binding |
| Fast red | **Failsafe / low voltage**: receiver voltage stayed low, so it centred the throttle while it still could |
| Solid red, no response | Not bound, or (after overvoltage) a dead receiver |

| Link Wireless Module LED | Meaning |
|---|---|
| Off | Not connected (app not running on a paired device) |
| Slow blue | Pairing mode |
| Solid blue | Connected |

## Traxxas Link Model Memory

Each time the TQi binds to a new receiver it remembers that receiver and its settings. Switch on
the transmitter and any receiver it knows, and it loads that model's settings by itself: there's
no model list to pick from.

- Up to **30 models**. Binding a 31st removes the one used longest ago, unless it's **locked**.
- A receiver can be bound to several TQi transmitters (Traxxas says up to 30 too), so any of your
  radios can drive any of your models.
- **Lock a model:** both on → hold MENU → MENU ×3 (green blinks 4 times) → SET → SET (red ×1) →
  MENU (red ×2) → SET (fast green). MENU + SET to drive.
- **Unlock:** as above but press SET twice at the fifth step. **Unlock all:** MENU twice at the sixth
  step, then SET.
- **Delete a model:** both on → hold MENU → MENU ×3 → SET → MENU (green ×2) → SET → SET.

## Factory defaults (model profiles)

The first-generation manual resets to a **profile**, a set of servo directions for a group of
Traxxas models: transmitter off → hold MENU and SET → switch on → release when red blinks → press
MENU 0, 1, 2… times to pick the profile → SET. Profile 1 covers all 1/16 models, Revo, E-Revo,
Slash, Summit, T-Maxx and more; profile 2 the Bandit, Rustler, Stampede, E-Maxx and more. Trim
and end points may still need setting afterwards.

On the second-generation (R) radios you pick your model in the Traxxas Link app instead, which also
loads that model's TSM settings. Without the module, set servo directions by hand from the menu.

## Sources

- Traxxas, [TQi 6507R/6509R owner's manual (PDF)](https://cdn.shopify.com/s/files/1/0053/8932/0263/files/6507r6509rmanual.pdf)
- Traxxas, [TQi 6507/6508/6509 owner's manual (PDF)](https://cdn.shopify.com/s/files/1/0053/8932/0263/files/650765086509manual.pdf)
- Traxxas, [6533 TSM receiver instructions (PDF)](https://cdn.shopify.com/s/files/1/0424/5104/2453/files/KC2280-R03-6533-TQi2.4GHz-TSM_RX-Instructions_-_EN.pdf)
- Traxxas, [Exploring the premium features built into every TQi radio system](https://traxxas.com/news/how-to-become-tqi-power-user) (2021)
- Hobbies Direct, [6528](https://hobbiesdirect.com.au/Traxxas-TQi-Link-enabled-2.4Ghz-2ch-Radio-6528) and [6529](https://hobbiesdirect.com.au/Traxxas-TQi-Link-Enabled-2.4Ghz-3ch-Radio-6529) listings
