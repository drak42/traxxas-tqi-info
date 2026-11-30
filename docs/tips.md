# Tips and Troubleshooting

## Tips

- **Use the echo.** Lost in the menu? Hold **SET**: the LED blinks out where you are without
  changing anything.
- **Lock the knob when you're happy.** Set the Multi-Function knob to **Knob Disabled**: everything
  it set stays, and a knock in the bag can't change it.
- **Lock your favourite models.** With 30 model memories, binding a 31st removes the oldest unless
  it's locked.
- **Bind every radio to every truck.** A receiver can know several TQi transmitters, so any radio
  you pick up drives any truck you own.
- **TSM off before trimming.** Otherwise TSM fights the trim and you set it wrong.
- **Recalibrate the ESC** after changing throttle trim, sub-trim or end points.
- **Stand in the middle** of where you drive fast, not at the far end.
- **Fresh alkaline AAs** before a long day; stop at the first red flashing.
- **Point the transmitter at the model.** The front of the radio gives the best range.

## Troubleshooting

| Problem | Likely cause | Fix |
|---|---|---|
| Transmitter LED flashes red (medium) | Low batteries | New AA alkaline cells |
| Both LEDs fast red | Link lost (range, batteries, antenna) or receiver low voltage | Switch off and on; check the antenna, batteries and BEC voltage |
| Receiver slow red, won't bind | Too far, or low receiver voltage | Within 1.5 m; 4.8–6.0 V on the receiver; redo the [binding](setup-guide.md#2-binding) steps |
| Receiver solid red, nothing works | Not bound, **or** destroyed by overvoltage | Rebind; if it still won't, check the BEC wasn't above 6 V |
| Knob does nothing, LED fast green | Throttle Trim Seek | Turn the knob until the LED stops flashing |
| Knob does nothing, LED normal | Knob is set to **Knob Disabled** | Menu 1 → choose a function |
| No CH3/CH4 on a TRX-4 | 2-channel transmitter | Use a 4-channel TQi |
| Car pulls or wanders with TSM | Wrong model profile, or no Link module | Choose the model in the app; or turn TSM down/off |
| Steering trim seems to drift | TSM on while trimming | TSM off, trim, TSM back on |
| Car creeps or drags at neutral | Throttle neutral off | Recalibrate the ESC; or throttle trim |
| "8 fast red" when pressing SET | Not allowed (e.g. deleting a locked model) | Unlock the model first |
| Settings change when switching trucks | That's model memory: each receiver has its own settings | Set each truck while it's on |
| App won't find the module | Module not in pairing mode | Press the module button, then tap search within 10 s |
| Servo runs the wrong way | Reversed for a different model | Channel Setup → Servo Reversing, or pick the model in the app |
| Steering buzzes at full lock | End points past the mechanical stops | Reduce the steering end points |

## Safety

- Always switch the **transmitter on first and off last**.
- Range-test before each run.
- The failsafe returns the throttle to neutral if the signal is lost. Test it with the wheels off the
  ground: switch the transmitter off and check the motor stops.

## Sources

- Traxxas, [TQi 6507R/6509R owner's manual (PDF)](https://cdn.shopify.com/s/files/1/0053/8932/0263/files/6507r6509rmanual.pdf)
- Traxxas, [6533 TSM receiver instructions (PDF)](https://cdn.shopify.com/s/files/1/0424/5104/2453/files/KC2280-R03-6533-TQi2.4GHz-TSM_RX-Instructions_-_EN.pdf)
- Big Squid RC, [Watch what the receiver receives](https://bigsquidrc.com/losing-grip-watch-what-the-receiver-receives)
