# What's new in Light Spark 2.0

Your existing shows open as they are. Everything below can be typed on the command line, found on the Tools page, or both. Type `help` for the full list.

## Newest update

- **Copy cues out of an FLX show.** Tools → Other shows now opens `.zos` files too, and one button ticks just the cues you don't have.
- **Safer output.** Only Light Spark itself can send DMX through its output, not a website or another program on the same computer.
- **Licences are checked properly.** They still work with no internet, so losing the Wi-Fi never turns your lights off.
- **Updates come from a new place.** There's nothing to do: this update moves you over.

## Running a show

- **USB DMX reconnects by itself.** Knock the cable out and Light Spark warns you, then carries on within a second or two of it going back in, even in a different USB socket.
- **Speed and freeze.** `rate 150` runs cues half as fast again. `freeze` holds every fade and effect where it is until you press GO or type `unfreeze`.
- **Times off.** `times off` makes cues snap, for stepping through a show quickly.
- **GO countdown.** `learn alerts` remembers the time between your GOs, then counts down to each one.
- **Manual crossfade.** `manual` fades into the next cue by hand.
- **Allfade.** `cue 5 allfade` makes a cue fade out every other cue list.
- **Timed events.** `at 18:30 macro 1` runs something at a time of day.
- **Lock.** `lock` leaves only GO and Back working. `lock screen` puts your own picture over every screen, and opens with your fingerprint on a Mac, a PIN, or your phone.

## Building cues

- **Cue parts.** Some lights in a cue can take their own time: `cue 5 part 2 time 20`.
- **One after another.** `cue 5 delay 0 thru 3` starts the selected lights in turn.
- **Record only.** `record only cue 5` saves just what you changed.
- **Undo for the whole show.** `undo show` brings back a deleted or changed cue, group, palette, effect or macro.
- **Staging.** `staging on` lets you try things without the lights moving. `execute 3` fades it on over 3 seconds.
- **Cue photos.** `photo` keeps a picture of the stage with a cue.

## Colour, effects and pixels

- **Effect builder.** Make your own chases, waves, and lists of looks.
- **Gels.** `lee 201` or `rosco 02` gives you that gel's colour.
- **Spread colours and movement.** `red thru blue`, or `pan 90 thru 160`, across the selected lights.
- **Nudge a colour.** `warmer 10`, `cooler 10`, `paler 20`, `deeper 20`, `tint green 15`.
- **Colour temperature buttons** on lights that have their own whites.
- **Pixel mapping.** Play patterns, words, pictures or video across your lights.
- **LED tape** in the 3D visualiser.

## Choosing lights

- **Patterns.** `1 thru 10 odd`, `every 3`, `reverse`, `shuffle`, `mirror out`.
- **Query.** `query red not group Front`, `query in cue 5`, `query below 50`.
- **Flash.** Blinks the selected lights so you can find them.
- **Simpler groups.** `group Front = 1 thru 6`, or press Create Group.

## Faders

- Flashes that fade up, stay and fade out by themselves, and a solo flash that takes the other lights out.
- `fader 3 at 80 time 5` moves a fader for you.
- A fader for how fast cues run.

## Your real rig

- **Rig page.** Flip pan or tilt, set movement limits, choose a dimmer curve or draw your own, set a maximum level, preheat, and lamp on or off.
- **Patch and DMX page.** See every channel being sent, and bring any address on to find what's plugged in where.
- **Patch as a spreadsheet**, out and back in.
- **New show from this one**, keeping the lights, groups and palettes.
- **Notes** on each light.

## Working with other things

- **OSC out**, plus MIDI notes and plain text messages, so a lighting cue can start sound or video.
- **OSC in** for levels, colours, cue lists and macros. The common messages made for an ETC Eos desk work too.
- **Compare two shows**, or borrow cues and palettes from another one.
- **LX Remote on iPhone** can unlock a locked console.

## Fixed

- Cues now bring an effect back with its own colours, size and spread.
- Changing an output setting while a USB dongle was unplugged no longer forgets which dongle you chose.
- The fixture list is clearer, faders and the colour wheel are smoother, and the Tools page is new and scrolls.
