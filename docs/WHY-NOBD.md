# Why NOBD Exists: The Evidence

**First, a big thank you to the community.** People built test rigs, ran thousands of dashes, posted their raw data, and kept pushing until the answers were solid. Special thanks to **lethalmonk6** and **VodkaGobalsky**, whose testing is the backbone of this page, and to everyone else who tested boards, asked hard questions, and called out what didn't hold up. Their work found where my original explanation was wrong, and this page is more accurate because of it. That's exactly how this should work.

And thank you to everyone who has downloaded, flashed, played on and talked about NOBD. Together, the firmware and the NOBD desktop app have passed 1,650 downloads on GitHub, and it's still going strong. Thanks for all the support.

NOBD rests on one claim: **Marvel vs. Capcom 2 reads the controller once per frame and only dashes when both punches are new on the same read, so a two-button press that lands a few milliseconds apart sometimes splits across the frame boundary.** That happens on every controller, at every polling rate, on Steam and on Dreamcast. NOBD's sync window closes that gap on the controller. This document is the evidence. For what NOBD is and why we think it is fair, see the **[Position Statement](POSITION.md)**.

> NOBD was built for and tested on Marvel vs Capcom 2 (via Marvel vs Capcom Fighting Collection on Steam). That is the proven case. I'm a cloud engineer, not a firmware dev. If you spot something wrong, correct me. People did, and this page is better for it (see the correction below).

---

## Correction (December 2026)

Earlier versions of this page said that **1000Hz USB polling** was the cause: that a fast board exposes the finger gap, that Dreamcast's 60Hz read hid it, and that older, slower-polling boards grouped presses for you. **The polling part was wrong.** Controlled testing by the community shows that polling rate makes no measurable difference to dash success. What machine tests cannot show is whether the Dreamcast's frame-locked read, against the Steam build's jittery software-timed read, changes how consistent a *human* is, since players time their presses off the screen (see [Hardware-timed reads versus software-timed reads](FRAME-BOUNDARY.md#hardware-timed-reads-versus-software-timed-reads)). That is untested.

The testing that settled it:

- **lethalmonk6**: [PCB Dash Testing](https://docs.google.com/spreadsheets/d/1SEAjRUAZCXWzIu7c6LspJc8oNkgfAmZ3ynQ_aBzLxtU). A Raspberry Pi Pico driving the buttons on Steam, 5 runs of 100 dashes per gap, across seven boards, including this firmware with the sync window off at 1000, 500, 250 and 125 Hz.
- **VodkaGobalsky**: the [original relay-rig test](https://docs.google.com/document/d/1-kShrBweYHEj-UstW-Vx2FJ_OhwDhNQoqMzNtUNMwRw/edit) that first measured boards against arcade hardware and flagged the Xbox 360 TE.
- **And the many other community members** who tested boards, questioned the claims, and pushed for better evidence.

What changed is the *why*. The problem itself (two presses a few milliseconds apart split across the frame and the dash comes out as a jab) is unchanged, and so is what NOBD does about it.

---

## The problem

You press two buttons "together" and the game sees only one, then the other a frame later. You get a jab instead of a dash. Your fingers are never truly simultaneous: even fast, practiced inputs land a few milliseconds apart.

This is a documented community problem:

> *"I'm having trouble doing the 2-button dashes consistently... this might force me to get an actual fight stick with buttons I can assign the dash to."* ([Steam Community Discussion](https://steamcommunity.com/app/2634890/discussions/0/4755326933235585026/))

It is a [long-standing observation](https://archive.supercombo.gg/t/you-think-mvc2-is-hard-to-play-on-pad/133861): MvC2 does not recognize buttons pressed together unless they land in the same frame. That is not new to modern hardware. Dashing has always been hard, on arcade and Dreamcast too.

---

## How MvC2 reads input

The game reads the controller once per frame, about every 16.7 ms, and the dash check requires both punches to be new presses on that read. There is no buffer and no leniency. (The code reading for both Dreamcast and Steam is in [Two-Button Inputs and the Frame Boundary](FRAME-BOUNDARY.md#marvel-vs-capcom-2-gives-no-slack).)

We also tested it from outside: single button pulses of exact durations, sent through a virtual controller (ViGEmBus), counting how many the game registered. If a game reads once per frame, catch rate is about pulse / 16.7 ms.

| Pulse duration | Caught | Rate | Predicted (1 read/frame) | Predicted (3 reads/frame) |
|---------------|--------|------|--------------------------|---------------------------|
| 1ms | 1 / 20 | 5% | 6% | 18% |
| 8ms | 10 / 20 | 50% | 48% | 100% |
| 16ms | 20 / 20 | 100% | 96% | 100% |

The results match one read per frame. For comparison, [SF6 reads inputs three times per frame](https://www.eventhubs.com/news/2023/jun/17/sf6-input-trouble-breakdown/) and would catch a 1ms pulse about 18% of the time.

---

## Why two presses split, and why polling rate doesn't matter

If the frame read lands between your two presses, the game sees one button on one frame and the other on the next. For a board that passes presses straight through, the chance of a clean read is about **1 minus the gap divided by 16.7 ms**: about 82% at a 3 ms gap, 76% at 4 ms and 70% at 5 ms.

The board's polling rate does not change that average. A slow board splits presses less often, but each split is held for its whole poll interval, so the game is more likely to see it. A fast board splits more often, but each split lasts about a millisecond, and the game usually misses it. The two cancel out. lethalmonk6's measurements agree (successful dashes out of 100, average of 5 runs, Steam):

| Board | Polling | 3 ms gap | 4 ms gap |
|---|---|---|---|
| Expected for a pass-through board | any | 82 | 76 |
| Stock GP2040-CE 0.7.12 (RP2040 Advanced Breakout Board) | 1000 Hz | 84.4 | 76.8 |
| This firmware, sync window off | 1000 Hz | 85.6 | 73.4 |
| This firmware, sync window off | 500 Hz | 81.8 | 73.4 |
| This firmware, sync window off | 250 Hz | 82.2 | 76.4 |
| This firmware, sync window off | 125 Hz | 82.8 | 75.8 |
| Brook UFB-Fusion (firmware 4.1.0) | 1000 Hz | 81.0 | 76.4 |
| Hori Real Arcade Pro VX-SA (Xbox 360) | 250 Hz | 72 | 70 |
| Eightarc Fusion / Qanba Q4 RAF | 250 Hz | 78.5 | 75.5 |

Every board, at every polling rate, lands on or near the expected line. Changing this firmware's polling rate from 1000 Hz down to 125 Hz changed nothing. (The Hori and Eightarc rows are from fewer runs: one or two at 3 and 4 ms.)

---

## The one board that groups: the Xbox 360 Mad Catz TE

One board does not follow the line. In lethalmonk6's test the Xbox 360 Mad Catz TE/SE board dashed 100 out of 100 in every run at gaps of 0, 1, 2 and 3 ms, then dropped to the expected rate (average of 5 runs, Steam, 250 Hz):

| Board | 1 ms | 2 ms | 3 ms | 4 ms | 5 ms | 6 ms |
|---|---|---|---|---|---|---|
| Expected for a pass-through board | 94 | 88 | 82 | 76 | 70 | 64 |
| Xbox 360 Mad Catz TE/SE | **100** | **100** | **100** | 75.2 | 76.8 | 63.2 |

That is a board holding the first press for about 3 ms so a close second press joins it. It is not slow polling: the other 250 Hz boards in the same test follow the normal line. VodkaGobalsky's earlier relay test was the first to catch it, and put the window at about 5 ms; lethalmonk6's Pico test, which drives the buttons electronically with no relays, measures about 3 ms. The firmware is closed, so the mechanism is inferred from these results.

The TE has been sold and used at tournaments for years. It is the closest precedent for what NOBD does, but it is one board, not the norm.

---

## How NOBD fixes it

When a new press is detected, the firmware holds it briefly (default 5ms) instead of reporting it immediately. Additional presses during that window join it. When the window expires, or as soon as a second attack button lands, they commit together, on the same report. So two presses within 5 ms of each other always reach the game on the same frame.

Stock firmware, GP2040-CE included, sends each change the moment the USB endpoint is free (you can see this in its XInput and HID drivers: build the report, and if it changed and the endpoint isn't busy, send it). It does not wait or group, so whether two near-simultaneous presses reach the same frame read is down to where that read happens to fall. NOBD replaces that with a deliberate window: sized to a finger gap (5ms) and anchored to your press.

The pipeline is identical except for one box, and even the default timing matches. Stock GP2040-CE already runs a 5ms debounce by default (`DEFAULT_DEBOUNCE_DELAY = 5`); NOBD's window defaults to the same 5ms (`DEFAULT_NOBD_SYNC_DELAY = 5`), in the exact same slot. The two are mutually exclusive in the firmware:

```
STOCK GP2040-CE (default):  button -> GPIO -> debounce: 5ms per-pin noise filter  -> state -> USB report*
NOBD (default):             button -> GPIO -> sync window: 5ms, wait for intent    -> state -> USB report*

* sent on change; the host collects it at its next poll
```

NOBD does not add a stage. It occupies the same slot as debounce and uses the same default 5ms. The only change is what that 5ms does: debounce filters per-pin noise, NOBD waits for your presses to finish landing, then commits them together. (One honest difference: NOBD's 5ms is a wait before the press commits, so it adds up to 5ms of first-press latency, where debounce accepts the press instantly and locks out after. See the tradeoff below.)

- **Releases apply immediately.** Negative edge and fast inputs are unaffected.
- **Bounce filtering is built in.** The buffer is continuously validated against live GPIO, so a press that bounces off during the window is dropped before commit.
- **It replaces stock debounce.** The two are mutually exclusive.
- **Polling rate is not part of the fix.** Changing it does not change dash success, as the tests above show. Leave it at whatever your platform uses.

---

## The latency tradeoff (honest)

NOBD is not "zero added latency." It trades up to 5ms of first-press latency for reliable simultaneous delivery. That 5ms is:

- Less than one-third of a single 60fps frame (16.67ms).
- The same timing budget stock debounce already spends filtering noise.

For a lone attack button, that wait pushes the press into the next frame about 30% of the time (5 divided by 16.7). For two presses within the window, it eliminates the split. You trade a little speed for consistency. That is the whole deal, and it is a tradeoff, not a free advantage. If you don't need two-button consistency, turn the window off.

---

## References

**Independent measurement (simultaneous inputs):**
- [lethalmonk6: PCB Dash Testing](https://docs.google.com/spreadsheets/d/1SEAjRUAZCXWzIu7c6LspJc8oNkgfAmZ3ynQ_aBzLxtU): Pico rig, 5 x 100 per gap, polling rates 125 to 1000 Hz.
- [VodkaGobalsky: fightstick PCB simultaneous-input testing](https://docs.google.com/document/d/1-kShrBweYHEj-UstW-Vx2FJ_OhwDhNQoqMzNtUNMwRw/edit) ([results sheet](https://docs.google.com/spreadsheets/d/1vEVrtz8GtJeNy-Z8o4570mGBJNZVVddSv3yX_UgKpRI/edit)): the original relay-rig test that first flagged the Xbox 360 TE.

**Input systems:**
- [Two-Button Inputs and the Frame Boundary](FRAME-BOUNDARY.md): how other games handle the same problem, with sources.
- [SF6 Input Polling Analysis](https://www.eventhubs.com/news/2023/jun/17/sf6-input-trouble-breakdown/): SF6 reads inputs 3x per frame.

**Dreamcast and arcade hardware:**
- [Dreamcast Maple Bus](https://dreamcast.wiki/Maple_bus)
- [KallistiOS maple.h](http://gamedev.allusion.net/docs/kos-current/maple_8h_source.html): VBlank-driven Maple DMA source.

**Switch bounce:**
- [A Guide to Debouncing](https://www.ganssle.com/debouncing.htm): Jack Ganssle's switch bounce study.

**Community reports:**
- [MVC Fighting Collection: Steam Discussions](https://steamcommunity.com/app/2634890/discussions/0/4755326933235585026/)
- [Shoryuken Archive: MVC2 on Pad](https://archive.supercombo.gg/t/you-think-mvc2-is-hard-to-play-on-pad/133861)

**NOBD project:**
- [GP2040-CE NOBD Repository](https://github.com/t3chnicallyinclined/GP2040-CE-NOBD)
- [Finger Gap Tester](https://github.com/t3chnicallyinclined/finger-gap-tester)
- [Position Statement](POSITION.md)
