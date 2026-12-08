# NOBD Position Statement

## The whole feature in one picture

Stock GP2040-CE already waits with a 5ms debounce by default to filter switch noise. NOBD sits in that exact same slot and uses the same default 5ms, spending it to wait for your two presses to land together instead:

```
Stock GP2040-CE (default):  press -> GPIO -> debounce: 5ms noise filter       -> state -> USB report
NOBD (default):             press -> GPIO -> sync window: 5ms, wait for intent -> state -> USB report
```

Same pipeline. Same slot. Same default 5ms. The only change is what the 5ms does. (NOBD's wait happens before the press commits, so it costs up to 5ms of first-press latency, which is the honest tradeoff.)

## What NOBD is

A controller has one job: deliver what you meant to do to the game intact.

**Intent** is what you meant. "Both punches, together."

Nothing reads your mind, so every layer infers what you meant from a slice of time:

- Human intent lands a few milliseconds apart. Press two buttons "together" and your fingers are that far apart. That gap is one intention, not two. (Measure your own with the [Finger Gap Tester](https://github.com/t3chnicallyinclined/finger-gap-tester).)
- Marvel vs. Capcom 2 reads the controller once per frame, every 16.7ms, and only dashes when both punches are new on the same read.

The whole problem in one line: **the game reads finer than human intent resolves.** Each frame read is a single instant. When it lands inside a 3ms finger gap, one intention is sliced into two inputs, one frame apart, and handed to the game as if you meant them apart. The dash comes out as a jab. That is a measurement error: reading intent at a resolution where intent does not resolve. For a board that passes presses straight through, the chance is about the gap divided by 16.7ms: roughly 1 in 5 at a 3ms gap, 3 in 10 at 5ms. That is true on every board and at every polling rate. Polling rate is not the cause; community testing (see [Why NOBD Exists](WHY-NOBD.md)) showed it makes no difference.

Every input layer is already an intent-reading system. Input buffers, debounce, and SOCD cleaning all exist to infer what you meant from imperfect signals. Two-button leniency has always lived in the game itself, because a game can't make every stick PCB on the market add its own buffer. Many fighting games accept a second button a frame or more late for exactly this reason ([the list, with sources](FRAME-BOUNDARY.md)). MvC2 never did, so the controller is the only place left to put it.

NOBD adds a short window on the controller, sized to a finger gap (5ms) and anchored to your first press. Presses that land inside it are sent together, so the frame read can't fall between them.

## What NOBD does and does not do

It does:

- Change WHEN a real press is reported, never WHICH buttons.
- Group presses you physically made so they land on the same frame.
- Cost you latency to do it. A tradeoff, not a free gain.

It does not:

- Invent, predict, or fabricate any input. You press both buttons, or nothing happens.
- Automate anything. It cannot dash, tech, or act for you.
- Delay your releases (default). Negative edge and fast inputs stay as quick as a raw stick.

The entire feature is one function, public and auditable: [src/gp2040.cpp](https://github.com/t3chnicallyinclined/GP2040-CE-NOBD/blob/main/src/gp2040.cpp).

## On fairness

NOBD is in the same family as features every legal controller already runs. Debounce filters switch noise. Deadzones condition analog input. SOCD cleaning resolves impossible directions, and is required at tournaments. All of them condition your raw input to preserve intent. None automate anything. NOBD is the same category.

Cheating fabricates intent. An aimbot aims for you, a macro presses for you, OBD fires two buttons from one. Every cheat acts on intent you never performed. NOBD acts only on intent you physically demonstrated. One invents what you meant. The other delivers it.

**Nothing about it is humanly impossible.** MvC2 has no leniency: both buttons have to be new on the same frame read. Without a window, a real finger gap splits whenever the read lands inside it. Whether a player timing to the frame can steer clear of that, especially on Dreamcast where the read is locked to the video signal, is still an open question that hasn't been tested ([details](FRAME-BOUNDARY.md#hardware-timed-reads-versus-software-timed-reads)). A sync window just counts two presses a few milliseconds apart as simultaneous. You still have to press both, and if you're outside the window it still drops. Press the buttons within the contract and the contract is good.

**It makes one thing the same for everyone.** Whether a two-button press lands on one frame depends on the setup. Most boards pass presses straight through, so the result depends on where the frame read lands. The Mad Catz TE groups presses up to about 3ms. Dreamcast reads in step with the video signal, while the Steam build's reads drift. Board firmware and settings like debounce shift it further. Online play adds frame-time hiccups and rollbacks on top, which make the read timing even harder to predict. Same hands, same press, different results depending on the hardware and the connection. A sync window replaces all of that with one rule: two presses within the window count as simultaneous, every time, wherever the read lands. It doesn't make anyone better. It makes a simultaneous press mean the same thing on every setup. Because NOBD is open, free and adjustable, anyone can run the same rule, and a tournament could set a standard value if it wanted to.

NOBD breaks no existing tournament rule. It is not a macro, turbo, rapid-fire, or compound input. Whether a tournament should write a rule about it is a decision for tournament organizers and the community, not for us, and not for any other firmware project.

**There is a precedent on retail hardware.** VodkaGobalsky's relay test first caught it, and lethalmonk6's Pico test confirmed it: the Xbox 360 Mad Catz TE/SE board registers both buttons 100 times out of 100 at gaps up to 3ms, where the other boards tested split them roughly 1 time in 5. It groups presses, much like NOBD does, inside closed firmware nobody can read. It has been sold and used at tournaments for years. It is one board, not the norm: the other boards tested follow the expected split rate. ([Details and numbers](WHY-NOBD.md#the-one-board-that-groups-the-xbox-360-mad-catz-te).)

The differences: NOBD's window is 5ms by default instead of about 3ms, it is a setting the player can change or turn off, and the code is public so anyone can check exactly what it does.

## On being one implementation among many

Every fightstick firmware is an opinionated implementation. GP2040-CE makes choices: how it debounces, which SOCD modes it ships, how it reports state. Brook makes choices too, behind closed source nobody can read. Every board on the market is some maker's private opinion about how a controller should turn your fingers into inputs. There is no neutral, "true" firmware. There are only implementations, each with a point of view.

NOBD is ours, and it is the only one you can actually read. The closed boards ask you to trust their choices blind. We published every line of ours. If you think our choice is wrong, point at the exact code and say why. Nobody can do that with a Brook.

And no firmware project gets to rule a tournament. "Cheating" is a determination made by tournament organizers and the community against an actual ruleset. A maintainer of a competing implementation calling our choice cheating is stating an opinion, and their opinion carries exactly as much official weight as ours, which is none. We are not the arbiter either. Neither are they.

You can disagree with the design. That is a design opinion. It is not a cheating verdict, and no one outside a ruleset gets to make it one.

## Verify it yourself

Don't take our word for any of this:

- **Read the code.** The whole feature is one function: [src/gp2040.cpp](https://github.com/t3chnicallyinclined/GP2040-CE-NOBD/blob/main/src/gp2040.cpp).
- **Measure your own finger gap** with the [Finger Gap Tester](https://github.com/t3chnicallyinclined/finger-gap-tester).
- **See the evidence** that the problem is real: [Why NOBD Exists](WHY-NOBD.md).

Open source exists precisely so people can build their own implementations. That is what we did, in the open. Read it, and decide for yourself.
