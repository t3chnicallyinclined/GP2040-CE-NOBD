# Two-Button Inputs and the Frame Boundary

Last checked: 21 November 2026. Xbox 360 TE section updated 7 December 2026 with newer test results.

A two-button press splitting across the frame boundary is a known issue that fighting games have been coding around since at least 1999. Marvel vs. Capcom 2 never did, and at least one old controller board, the Xbox 360 TE, bridges the gap in hardware. Others, such as the Qanba Obsidian, are suspected of the same but have not been tested. This page lists what is known, with sources; every link and quote was fetched and checked on the date above.

## The facts in brief

- **The cause is simple.** These games read the controller once per frame, every 16.7 ms. Two buttons pressed "together" land a few milliseconds apart, so the read sometimes falls between them.
- **Capcom's own code handled it in 1999.** Street Fighter III: 3rd Strike counts last frame's press when the second button arrives.
- **At least twenty games since accept a second button one to three frames late.** Three were patched specifically to remove a same-frame requirement, and one of those patch notes calls the requirement a bug.
- **Reference pages describe the allowance as deliberate.** Dustloop: "Kara cancels were put in by developers as a way to make inputs a bit more lenient."
- **Some games never added it.** Marvel vs. Capcom 2 requires both buttons on the same frame, on Dreamcast and on Steam. Tekken 7, Samurai Shodown and Garou are also strict.
- **The PC version reads on a software clock.** The Dreamcast read is timed by the video hardware. The Steam read is timed by the game's own loop, and its spacing varies from read to read.
- **At least one controller board bridges the gap in hardware.** The Xbox 360 TE registered every press at gaps up to 3 ms, 5 runs of 100, where about 82% is expected at 3 ms.
- **NOBD does the same thing on the controller, in the open.** It costs up to 5 ms on a lone press.

## Why two buttons split

A game of this era reads the controller once per frame, every 16.7 ms. Two buttons pressed "together" are really a few milliseconds apart. If the read lands between them, the game sees one button on one frame and the other on the next, and a dash comes out as a jab.

For a controller board that passes presses straight through, the chance of a clean read is 1 minus the gap divided by 16.7 ms: about 88% at a 2 ms gap, 70% at 5 ms and 40% at 10 ms. The board's polling rate does not change that average. A slower poll makes splits rarer but larger, and the two cancel. Community testing has since measured this: lethalmonk6 ran this firmware with the sync window off at 1000, 500, 250 and 125 Hz and got 85.6, 81.8, 82.2 and 82.8 dashes out of 100 at a 3 ms gap, against about 82 expected ([PCB Dash Testing](https://docs.google.com/spreadsheets/d/1SEAjRUAZCXWzIu7c6LspJc8oNkgfAmZ3ynQ_aBzLxtU)).

## The Xbox 360 TE groups presses up to about 3 ms apart

lethalmonk6 tested seven boards on the Steam collection with a Raspberry Pi Pico driving the buttons electronically, no relays: 5 runs of 100 dashes at each gap ([PCB Dash Testing](https://docs.google.com/spreadsheets/d/1SEAjRUAZCXWzIu7c6LspJc8oNkgfAmZ3ynQ_aBzLxtU)). The Mad Catz TE/SE Xbox 360 board scored 100 in every run at 0, 1, 2 and 3 ms, then fell to the normal line.

| Board (Steam, average of 5 runs) | 1 ms | 2 ms | 3 ms | 4 ms | 5 ms | 6 ms |
| --- | --- | --- | --- | --- | --- | --- |
| Expected for a pass-through board | 94 | 88 | 82 | 76 | 70 | 64 |
| **Mad Catz TE/SE, Xbox 360, 250 Hz** | **100** | **100** | **100** | 75.2 | 76.8 | 63.2 |
| Akishop PS360+, 250 Hz | 92.8 | 93.0 | 86.4 | 78.2 | 76.6 | not run |
| Brook UFB-Fusion, 1000 Hz | not run | not run | 81.0 | 76.4 | 67.2 | 65.0 |
| Stock GP2040-CE 0.7.12, 1000 Hz | not run | not run | 84.4 | 76.8 | 70.0 | 65.0 |

The PS360+ sits a few points above the expected line at 2 to 5 ms but never reaches 100; with one test, that is unexplained rather than proven.

### The earlier relay test

In VodkaGobalsky's relay test, the Xbox 360 Round 1 TE board registered every two-button press at gaps of 0, 2 and 5 ms: 300 out of 300 at 5 ms, where a pass-through board is expected to land about 70%. The Brook boards and the arcade hardware, on the same rig, followed the expected line.

Sources: [the write-up](https://docs.google.com/document/d/1-kShrBweYHEj-UstW-Vx2FJ_OhwDhNQoqMzNtUNMwRw/edit) and [the results sheet](https://docs.google.com/spreadsheets/d/1vEVrtz8GtJeNy-Z8o4570mGBJNZVVddSv3yX_UgKpRI/edit). The rig was a Raspberry Pi driving a relay module, 100 presses per gap. The numbers below are counted from the sheet's own 1 and 0 rows.

| Board and game | 0 ms | 2 ms | 5 ms | 10 ms | 15 ms |
| --- | --- | --- | --- | --- | --- |
| Expected for a pass-through board | 100 | 88 | 70 | 40 | 10 |
| **Xbox 360 TE, Alpha 3 (three runs)** | **100 / 100 / 100** | **100 / 100 / 100** | **100 / 100 / 100** | 68 / 73 / 66 | 21 / 29 / 17 |
| Xbox 360 TE, Capcom vs. SNK 2 | 100 | 100 | 100 | 99 | 80 |
| Arcade hardware direct (two runs) | 100 / 100 | 78 / 73 | 67 / 63 | 44 / 38 | 17 / 19 |
| Brook UFB, Alpha 3 (three runs) | 100 / 100 / 100 | 93 / 87 / 80 | 73 / 75 / 80 | 48 / 38 | not run |
| Brook UFB, Marvel vs. Capcom 2 (two runs) | 100 / 100 | 84 / 80 | 57 / 55 | 35 / 35 | 16 / 23 |
| Brook Retro Board, Marvel vs. Capcom 2 | 100 | 80 | 57 | 40 | 11 |

The write-up says of the Xbox 360 board: "If your presses are close enough, the game detects the action with 100% accuracy. Up to 5ms in difference. This means that it actually performed BETTER than playing straight on the actual arcade hardware itself."

What this does and does not show:

- **The board is grouping presses.** Both tests agree on that. The relay test put the window at about 5 ms; the Pico test, which has no relay timing error, puts it at about 3 ms. The Pico figure is the better one.
- **Slow polling alone cannot explain it.** The write-up credits polling rate, but a slower poll makes splits rarer and larger in equal measure, so it cannot lift a board to 100%. Something in that board's firmware is holding the first press.
- **The relay rig is imprecise, by the author's own note.** Relay timing varies by a few milliseconds, which is why its 5 ms figure was off. It still caught the right board: the difference between the TE and the others held up on the Pico rig.
- **Caveats.** The sheet's runs are not labelled by platform. Two arcade runs match the strict Alpha 3 pattern and are shown here; a third arcade run matches the lenient Capcom vs. SNK 2 and is left out. The Marvel vs. Capcom 2 tabs are in the sheet but not the write-up, and there is no Xbox 360 run for that game.
- **Not yet tested:** other boards people suspect of the same behaviour, such as the Qanba Obsidian and other Mad Catz boards (the PS3 TE, TE2 and TE S+).

## Marvel vs. Capcom 2 gives no slack

The two-punch dash in Marvel vs. Capcom 2 only fires when both punches are new presses on the same frame. This comes from reading the game's code on both platforms, which is not public, so there is no link to click.

- **Dreamcast:** the dash routine (`pl_dash_ck`, which calls `sw_now_ck`) compares the "pressed this frame" word against both punch bits and requires an exact match.
- **Steam collection:** the same test sits at address `0x14074BCB1`, on the same "pressed this frame" word.
- **Result on both:** light punch on one frame and heavy punch on the next never dashes. Holding one punch and pressing the other does not dash either. The lone punch falls through to the normal attack check and comes out as a jab or a fierce.
- **When each one reads the pad:** the Dreamcast polls the controller from its vertical-blank interrupt, once per frame on hardware timing. The Steam build polls once per frame from its own loop, measured at a median of 16.69 ms between reads with 93% of gaps between 15 and 18 ms.

### Hardware-timed reads versus software-timed reads

The dash rule is the same on both platforms, but the clock behind it is not. The Dreamcast read is driven by the video hardware; the Steam read is a function call in the game's own loop, and its spacing wanders.

|  | Dreamcast | Steam collection |
| --- | --- | --- |
| What triggers the read | The vertical-blank interrupt, from the video hardware | A call in the game's frame loop |
| Usual gap between reads | Set by the video signal | Median 16.69 ms. 51% of gaps are 16 to 17 ms and 93% are 15 to 18 ms |
| Longer gaps | None expected from the clock | 3.6% are 18 ms or more, 1.1% are 20 ms or more, 0.9% are 24 ms or more |
| Shorter gaps | None expected from the clock | 1.8% are under 14 ms; the shortest was 3 ms |
| Average rate | About 60 reads a second | About 60 reads a second (mean gap 16.6 ms) |
| How this is known | Reading the game's interrupt code. Not timed on a real console | One capture of 1,024 reads, about 17 seconds, on one PC |

The Steam figures are counted from a histogram of the game's own controller reads, timed from inside the running game on 2 September 2026 ([pollprobe.rs, lines 179 to 186](https://github.com/t3chnicallyinclined/nobd-desktop/blob/master/hook/src/pollprobe.rs#L179-L186)). The histogram is in 1 ms steps, and its last step holds everything at 24 ms and above. The Dreamcast side comes from reading the game's code, which is not public.

What the jitter changes, and what it does not:

- **It does not change the average odds for one two-button press.** The number of reads per second is the same, so a given gap is split just as often. This is arithmetic; it has not been measured here.
- **It does change consistency.** On the Dreamcast the frame boundary arrives on a fixed beat. In the Steam capture, 93% of boundaries arrived within about 1.5 ms of the usual spot and the other 7% were further off. The same hand timing can therefore land on different sides of a boundary from one attempt to the next.
- **It should matter most for inputs paced across frames.** A wavedash needs a down press read on one frame and both punches read on a later one, so it depends on where consecutive boundaries fall. This follows from the dash rules in the code; it has not been tested.
- **Players learned the game on the fixed clock.** On arcade and Dreamcast the rhythm players trained was always met by the same spacing. This is a reasoned explanation for why the PC version can feel less consistent; the effect on players has not been measured.
- **One capture, one PC.** Other machines may be tighter or looser.

Marvel vs. Capcom 2 reached arcades in 2000 ([Wikipedia](https://en.wikipedia.org/wiki/Marvel_vs._Capcom_2:_New_Age_of_Heroes)). Of the 20 games listed below, only Street Fighter III: 3rd Strike is older, released 12 May 1999 ([Wikipedia](https://en.wikipedia.org/wiki/Street_Fighter_III:_3rd_Strike)).

## Three ways games give slack

Games that accept a late second button do it in one of three ways.

- **Cancel (also called "kara cancel").** The first button registers and its move really starts. When the second button arrives a frame or two later, the game throws that move away and starts the two-button move. Nothing is delayed, but for one frame the wrong move was happening, which is why its voice line can sometimes be heard.
- **Join.** Nothing starts early and nothing is delayed. The game counts last frame's press as still new when the second button arrives.
- **Hold.** The game waits a moment before acting on the first press, so a late second press lands with it. The wrong move never shows, but every lone press pays the wait.

The Marvel 3 wiki walks through a cancel step by step: "On the next frame, the game sees the second attack button, and realizes that the actual input being sent by the player is a two-button dash input ... It cancels the attack it just started, and has the character start to dash instead." ([SuperCombo, archived](https://web.archive.org/web/20250416111732/https://wiki.supercombo.gg/w/UMVC3/Strategy))

Why developers add it, in the words of two reference pages:

- Dustloop: "Kara cancels were put in by developers as a way to make inputs a bit more lenient. For example, a player mistiming a A B as A\~B." ([Kara Cancel](https://www.dustloop.com/w/Kara_Cancel))
- inputlag.science: "if your gameplay has a feature where an action is triggers by pressing two buttons at the same time, you need to introduce a certain kind of input leniency. Otherwise, getting the button presses exactly at the same time is hard to perform." ([Game Engine Lag](https://inputlag.science/engine))

## Twenty games that accept a late second button

Each quote below was found on the linked page when checked. "Window" is how far apart the two presses can be.

| # | Game | Year | Window | Method | What the source says |
| --- | --- | --- | --- | --- | --- |
| 1 | Street Fighter III: 3rd Strike | 1999 | 1 to 3 frames | Join and cancel | "Almost all normal attacks can be canceled into a special or a multi-button command within three frames of startup." [SuperCombo](https://wiki.supercombo.gg/w/Street_Fighter_3:_3rd_Strike/Glossary) |
| 2 | BlazBlue: Calamity Trigger | 2008 | About 1 frame | Cancel | "to allow an input such as A+B to allow you to Barrier without forcing the player to hit both buttons on strictly the same frame." [Dustloop](https://www.dustloop.com/w/BBCT/Arakune) |
| 3 | Street Fighter IV series | 2008 | 1 frame | Cancel | "This likely exists to reduce the execution barrier when performing moves that require simultaneous button presses" [SuperCombo](https://wiki.supercombo.gg/w/Ultra_Street_Fighter_IV/Advanced_Techniques) |
| 4 | Akatsuki Blitzkampf Ausf. Achse | 2008 | 2 frames, was 1 | Join | "In AA, you have 2F to press both buttons" [Mizuumi](https://wiki.gbl.gg/w/Akatsuki_Blitzkampf/Changelog/Ausf_Achse) |
| 5 | The King of Fighters XIII | 2010 | 4 frames | Hold | "all normals had 4f of intentional extra delay" [Orochinagi](https://orochinagi.com/?p=24120) (community tester) |
| 6 | Ultimate Marvel vs. Capcom 3 | 2011 | 1 to 2 frames | Cancel | "If a player presses one of the two buttons slightly (as in 1-2 frames) earlier than the other, the game will still allow the player to dash." [SuperCombo, archived](https://web.archive.org/web/20250416111732/https://wiki.supercombo.gg/w/UMVC3/Strategy) |
| 7 | Melty Blood Actress Again Current Code | 2011 | 1 frame | Cancel | "1 frame leniency on multi-button inputs" [Mizuumi](https://wiki.gbl.gg/w/Melty_Blood/MBAACC/Advanced_Mechanics) |
| 8 | Guilty Gear XX Accent Core +R | 2012 | Frames 2 and 3 | Cancel | "This makes FD input less strict" [Dustloop](https://www.dustloop.com/w/GGACR/Tech) |
| 9 | Skullgirls, throw | 2012 | 2 frames | Cancel | "LP and LK don't need to be pressed on the exact same frame to input a throw." [Mizuumi](https://wiki.gbl.gg/w/Skullgirls/Advanced_Mechanics) |
| 10 | Skullgirls, button dash | 2021 patch | 1 frame | Join | "you can now press those two punches one frame apart instead of needing to press them on the same frame." [Mizuumi](https://wiki.gbl.gg/w/Skullgirls/Patch_Notes) |
| 11 | Dead or Alive 5 | 2012 | 1 frame | Hold | "The game intentionally delays the start of your attacks by 1 frame in order to properly add leniency to multi-button moves" [FreeStepDodge](https://www.freestepdodge.com/goto/post?id=357790) (forum post) |
| 12 | Persona 4 Arena Ultimax | 2013 | About 3 frames | Cancel | "There is an approximate 3F (speculated) window on most move's start-up to kara-cancel it into another." [Dustloop](https://www.dustloop.com/w/P4U2R/Universal_Strategy) |
| 13 | BlazBlue: Central Fiction | 2015 | 3 frames | Cancel | "In order to make multi-button presses and other inputs a little easier, the game has some leniency when it comes to activating moves." [Dustloop](https://www.dustloop.com/w/BBCF/Esoterica) |
| 14 | The King of Fighters XIV | 2016 | 1 frame | Join | "Now you have to press them the same frame or 1 frame apart for them to be considered a simultaneous input." [Orochinagi](https://orochinagi.com/?p=24120) (community tester) |
| 15 | Super Smash Bros. Ultimate | 2018 | 1 to 2 frames | Cancel | "Most jabs have a 1 frame window in which the attack can be cancelled into a short hop attack" [SmashWiki](https://www.ssbwiki.com/Attack_cancel) |
| 16 | Power Rangers: Battle for the Grid | 2019 | First few frames | Cancel | "Many normals can be canceled during the first few frames of their startup into a multi-button action with an overlapping input." [Mizuumi](https://wiki.gbl.gg/w/Power_Rangers:_Battle_for_the_Grid/System) |
| 17 | Guilty Gear Strive | 2021 | 3 frames | Cancel | "you will first get a normal which then gets canceled into Faultless Defense" [Dustloop](https://www.dustloop.com/w/GGST/FAQ) |
| 18 | Street Fighter 6 | 2023 | 1 frame, throw excluded | Cancel | "the game's input leniency on anything that requires 2 button presses" [SuperCombo](https://wiki.supercombo.gg/w/Street_Fighter_6/Kimberly) |
| 19 | 2XKO | 2025 | 1 to 2 frames | Cancel | "pressed 1 or 2 frames apart, attacks will cancel into an extended throw" [2XKO wiki, archived](https://web.archive.org/web/20260204211705/https://wiki.play2xko.com/en-us/Mechanics) |
| 20 | Avatar Legends, patch 1.05 | Recent | Not stated | Cancel | "Fixed bug where EX specials had to be input with two buttons on the exact same frame in some situations." [SuperCombo](https://wiki.supercombo.gg/w/Avatar_Legends/Version/1.05) |

Three of these were changed by patch specifically to remove a same-frame requirement: Skullgirls (row 10), Akatsuki (row 4) and Avatar Legends (row 20), which called the strict behaviour a bug.

## The code

Seven projects have the behaviour in source that anyone can open. Links go to the exact line; all but the Ikemen GO link are pinned to a fixed commit so the line number will not drift.

| Project | Line to open | What the code does | Method |
| --- | --- | --- | --- |
| Street Fighter III: 3rd Strike (decompilation) | [CMD\_MAIN.c, line 1652](https://github.com/crowded-street/3s-decomp/blob/be9b9bc/src/anniversary/sf33rd/Source/Game/CMD_MAIN.c#L1652) | `sw_work = ((chk_pl->sw_now) \| (wcp[cmd_id].old_now));` combines this frame's new presses with last frame's, then tests for the pair. | Join, 1 frame |
| Ikemen GO (open engine) | [input.go, line 635](https://github.com/ikemen-engine/Ikemen-GO/blob/master/src/input.go#L635) and [default config](https://github.com/ikemen-engine/Ikemen-GO/blob/develop/src/resources/defaultConfig.ini) | "button inputs will wait one additional frame before registering, making button combinations easier to perform but adding one frame of input lag." `ButtonAssist = 1` by default. | Hold, 1 frame |
| Schwarzerblitz (open engine) | [FK\_InputBuffer.cpp, line 287](https://github.com/AndreaJens/SchwarzerblitzEngine/blob/83287a2/schwarzerblitz_engine/SchwarzerblitzEngine/FK_InputBuffer.cpp#L287) | "It is very hard to press two buttons on exactly the same frame. If they are close enough, consider them pressed at the same time." Merge time is 20 ms in matches. | Merge, in milliseconds |
| Super Smash Bros. 64 (decompilation) | [ftcommonattack1.c, line 79](https://github.com/VetriTheRetri/ssb-decomp-re/blob/572a747/src/ft/ftcommon/ftcommonattack1.c#L79) | While `interrupt_catch_timer < 2`, a jab can be turned into a grab. | Cancel, 2 ticks |
| Super Smash Bros. Melee (decompilation) | [ftCo\_Catch.c, line 73](https://github.com/doldecomp/melee/blob/2f8eab8/src/melee/ft/kinds/ftCommon/ftCo_Catch.c#L73) | A dash attack or shield becomes a grab while a countdown is non-zero. The count lives in game data, not in the repository. | Cancel |
| Smash Ultimate (HDR mod scripts) | [attackdash.rs, line 67](https://github.com/HDR-Development/HewDraw-Remix/blob/c840834/fighters/common/src/general_statuses/attack/attackdash.rs#L67) | Reads `jump_mini_attack_enable_frame`; an attack becomes a short-hop aerial if jump follows inside that count. | Cancel |
| Universal Fighting Engine (Unity) | [official documentation, archived](https://web.archive.org/web/20250715180902/http://www.ufe3d.com/doku.php/global:advanced) | "Plinking in UFE works by prioritizing multiple button execution over single button execution." The engine is a paid product, so its source is not linked. | Cancel |

The 3rd Strike entry is Capcom's own logic, shipped the year before Marvel vs. Capcom 2. The same game was still strict for EX moves: players would "fail an attempted EX special move because they hit the two attack buttons one frame apart" ([SuperCombo](https://wiki.supercombo.gg/w/Ultra_Street_Fighter_IV/Advanced_Techniques)).

## NOBD in other games

NOBD's sync window is the "hold" method, moved from the game onto the controller. It holds the first attack button for up to 5 ms by default. If a second attack button arrives in that time, both are sent together at once; if none does, the first is sent when the window ends. Directions and releases are not held. The firmware is public: [GP2040-CE-NOBD](https://github.com/t3chnicallyinclined/GP2040-CE-NOBD).

**NOBD's position, stated as an opinion.** A controller sees that one button closed a few milliseconds before another. It cannot see whether the player meant one press or two. Two fingers do not close two switches at the same instant, so a controller that reports each change the moment it happens passes that gap on, and the game's once-per-frame read sometimes lands inside it. NOBD's design choice is to wait a few milliseconds for the player's intent before reporting, which is the same judgement the games above make in their own code. This is a view about where that judgement belongs, not a fact, and its price is the short delay on lone presses described below.

The same method, hold the first press and then send both, appears in these places:

| Where | Hold time | Runs in | Source |
| --- | --- | --- | --- |
| **NOBD sync window** | **About 5 ms** | **The controller** | [GP2040-CE-NOBD](https://github.com/t3chnicallyinclined/GP2040-CE-NOBD) |
| Xbox 360 TE board | About 3 ms, inferred from test results | The controller | lethalmonk6's and Vodka's tests above; the firmware is closed, so the mechanism is not confirmed |
| Ikemen GO | 1 frame (16.7 ms), on by default | The game engine | [input.go](https://github.com/ikemen-engine/Ikemen-GO/blob/master/src/input.go#L635) |
| Dead or Alive 5 | 1 frame (16.7 ms) | The game | [forum post](https://www.freestepdodge.com/goto/post?id=357790) |
| The King of Fighters XIII | 4 frames (67 ms) on normals | The game | [Orochinagi](https://orochinagi.com/?p=24120) |
| Mega Cat Studios emulator wrapper | 50 ms | A layer outside the game | [developer blog](https://megacatstudios.com/blogs/game-development/simultaneous-inputs-button-timing-buffering-for-mobile) |
| Schwarzerblitz | 20 ms, merged after the fact with no hold | The game engine | [FK\_InputBuffer.cpp](https://github.com/AndreaJens/SchwarzerblitzEngine/blob/83287a2/schwarzerblitz_engine/SchwarzerblitzEngine/FK_InputBuffer.cpp#L287) |

The closest written description of what NOBD does comes from Mega Cat Studios: "Buffering can be used to simulate this physical feedback by adding a delay for singular A/B presses (e.g, 50ms) and waiting for the other to be pressed. If the other is pressed at any point within the 50ms buffer window, they are both immediately submitted to the emulator at the same time."

How NOBD compares with the games on the list:

- **Same goal as all twenty.** Each one stops a near-simultaneous press from being read as two separate buttons.
- **Same method as four examples.** Ikemen GO, Dead or Alive 5, The King of Fighters XIII and the Mega Cat wrapper hold the press. Most others cancel instead, which adds no delay but can leak a frame of the wrong move.
- **Shorter hold.** About 5 ms against 17 to 67 ms for the in-game versions.
- **Different place.** NOBD runs on the controller. Apart from the Xbox 360 TE result and the Mega Cat wrapper, every example here is inside the game or engine.
- **One thing a game can do that NOBD cannot.** A game knows where its frame boundary is, so a one-frame window always catches a split. NOBD cannot see the boundary; it removes the gap before the game looks.
- **The cost is the same kind.** It is a trade, not a free gain. The player pays in response time for the consistency. The details are in the next part.

### The trade

A sync window gives consistency and takes response time. These are the defaults in the current release, nobd-29 ([config\_utils.cpp, lines 434 to 449](https://github.com/t3chnicallyinclined/GP2040-CE-NOBD/blob/v0.7.12-nobd-29/src/platform/config_utils.cpp#L434-L449)).

What the player gives up:

- **A lone attack button waits out the 5 ms window.** The game reads once per 16.7 ms, so that wait pushes a lone press across a frame boundary about 30% of the time (5 divided by 16.7). The press then registers one frame later than it would have.
- **A very short tap can be lost.** A button released before its window ends is not sent ([sync\_window.c, line 124](https://github.com/t3chnicallyinclined/GP2040-CE-NOBD/blob/v0.7.12-nobd-29/src/input/core/sync_window.c#L124)).

What the player gets:

- **Two attack buttons pressed within the window always reach the game together.** They are sent the moment the second one lands, without waiting out the rest of the window.

What it never does:

- **It never sends a button the player did not press,** and never sends one before it was physically pressed.
- **It never repeats or sequences inputs.** One press produces at most one input.
- **It never makes anything faster than the player's hands.** Every input reaches the game at the moment it was pressed or later.

A player who does not need two-button consistency is better off with the window turned off.

## NOBD and the Xbox 360 TE side by side

Both make two presses a few milliseconds apart arrive together: about 3 ms on the TE, 5 ms by default on NOBD. What differs is what is known about each and who controls it.

|  | Xbox 360 TE | NOBD |
| --- | --- | --- |
| Window | About 3 ms, measured | 5 ms by default, adjustable |
| Effect on a 3 ms gap | 100 out of 100 in every run of lethalmonk6's test | Grouped, by design |
| Effect on a 4 ms gap | About 75 out of 100, the normal rate | Grouped, by design |
| How it is known | Two community tests; the mechanism is inferred | Open source; the code states it |
| Why it does it | Unknown. Possibly a side effect of how the board debounces or scans its buttons | On purpose |
| Can the player adjust it | No | Yes, the window length is a setting |
| Can an organiser inspect it | No, the firmware is closed | Yes |
| Standing | Stock retail hardware, used at tournaments for years | Custom firmware |

## Games that stay strict

Not every game gives slack. These require the same frame, and they are where a controller-side window has something to fix.

| Game | Year | Evidence |
| --- | --- | --- |
| Marvel vs. Capcom 2 | 2000 | Code read on Dreamcast and Steam, described above. |
| Street Fighter Alpha 3 (CPS2) | 1998 | Vodka's arcade-direct runs follow the pass-through line: 78 and 73 out of 100 at 2 ms, 67 and 63 at 5 ms. The write-up: "There is a good chance 1 out of 5 activations would result in a miss inputting directly on arcade hardware". |
| Street Fighter III: 3rd Strike, EX moves only | 1999 | "it was not uncommon for players to fail an attempted EX special move because they hit the two attack buttons one frame apart." [SuperCombo](https://wiki.supercombo.gg/w/Ultra_Street_Fighter_IV/Advanced_Techniques) |
| Garou: Mark of the Wolves | 1999 | "Simultaneous inputs are just frame: have to be pressed on the exact same frame." [SuperCombo](https://wiki.supercombo.gg/w/Garou:_Mark_of_the_Wolves/Advanced_Techniques) |
| Tekken 7 | 2015 | If one punch lands a frame early, "you get a move as if you had only pressed left punch." [Wavu wiki](https://wavu.wiki/t/Controls) |
| Samurai Shodown | 2019 | "All multi-button presses (A+B, B+C, etc) require that all buttons be pressed on the same frame." [Mizuumi](https://wiki.gbl.gg/w/Samurai_Shodown/Controls) |

Capcom vs. SNK 2 is the opposite case in Vodka's data: on arcade hardware it stayed above 95% out to a 5 ms gap, so that game already forgives small gaps.

## What this does not prove

- **It is common, not universal.** Tekken 7, Samurai Shodown and Garou are strict, and The King of Fighters cut its window from 4 frames to 1 to reduce lag.
- **Most sources are community wikis.** No statement from Capcom, Arc System Works, SNK or Bandai Namco developers on two-button timing was found. The King of Fighters and Dead or Alive rows each rest on one community post.
- **Nothing says why Marvel vs. Capcom 2 is strict.** The code shows that it is. Whether that was a decision or simply never addressed is unknown.
- **The Xbox 360 TE window is inferred, not read from code.** Two community tests agree it groups; the relay-free Pico test puts the window at about 3 ms. The board's firmware is closed, and other boards people suspect have not been tested.
- **Years in the tables** are as given by the wikis and were not checked one by one, apart from the two release dates cited to Wikipedia.

## How the links were checked

Each page was fetched and searched for the quoted sentence on the as-of date above.

- **Wikis:** the quote was matched against the page text, or against the page's wikitext where the site blocks automated readers. All of them open normally in a browser.
- **Archived links:** the Marvel 3 and 2XKO wiki pages and the Universal Fighting Engine documentation are linked as Wayback Machine copies, because those are the copies the quotes were read from.
- **Code:** each file was downloaded at the linked commit and the line number confirmed.
- **Vodka's numbers:** counted directly from the 1 and 0 rows of the results sheet, not copied from its totals.
- **Not linkable:** the Marvel vs. Capcom 2 code reading, which is not public.
