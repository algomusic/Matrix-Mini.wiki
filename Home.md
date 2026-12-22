# Matrix Mini Synth User Manual

Matrix Mini is a two-voice polyphonic synthesiser for the sProject board, inspired by the EMS VCS3. Its 4 × 4 patch matrix connects two oscillators, one filter and one envelope per voice, with shared stereo delay and reverb. Control parameters with seven potentiometers and use a rotary encoder to navigate the matrix on a display. Play it with the seven touch pads or a MIDI keyboard.

## Getting started

1. Connect the stereo output and power the Mini over USB. Leave the pads untouched during startup calibration.
2. Startup recalls the factory **Init** patch. Touch a pad to set the pitch. If the output level is zero, select **Osc → Out** and turn up connection A with dial 4.
3. Hold the encoder button for about one second to open **Presets**. Turn **dial 4** to set master volume. The readout runs from **v0** to **v99**. Hold the encoder again to return to the matrix.

## Patch and edit

Rows are sources (**Kbd, Osc, Filt, Env**). Columns are destinations (**Osc, Filt, Env, FX & Out**). The display uses **X** for Out and effects. Turn the encoder to select a cell.

- An encoder click on an empty cell enables both **A** (circle) and **B** (diamond) connections, with A initally selected for editing. The next click selects B. The next click disconnects the cell. Double-click to disconnect it directly.
- Turn **dial 4** to set the level of the focused connection. Turning it up on an empty cell creates an A-only connection. For some connections with oscillators as the source the dial cross-fades between osc 1 and 2.
- **Dials 1–3** edit the source, and **5–7** edit the destination. On **Osc → Osc**, they edit Osc 1 on the left and Osc 2 on the right. The two-letter hint identifies the focused connection.

The dials use **pickup**. If a dial seems inactive after changing cells or loading a preset, turn it through the stored setting.

| Element | Three parameters |
| --- | --- |
| Kbd | Octave, key transpose, scale |
| Osc | Octave, fine tune, waveform |
| Filt | Cutoff, resonance, type |
| Env | Attack, sustain, decay/release |
| Out | Delay time, delay level/feedback, reverb level |

Oscillators can use sine, triangle, square, sawtooth or noise. The filter type moves through low-pass, band-pass and high-pass. Attack and decay/release give finer control at short times.

## Connection reference

Each matrix cell shows **Unconnected / A / B** as a Dot, Circle or Diamond icon.
Note that **PM** below means phase modulation, shown as **FM** on the display.

| From ↓ / To → | Osc | Filt | Env | Out |
| --- | --- | --- | --- | --- |
| **Kbd** | Osc 1 pitch / Osc 2 pitch | Key tracking / Wheel + aftertouch | Gate + peak / Velocity | Impulse / Aftertouch gain |
| **Osc** | Osc 2 PM / Ring mod | Blend / Osc 2 cutoff | Blend / Osc 2 release | Osc 1 audio / Osc 2 audio |
| **Filt** | Filter PM / Wavefold | Drive / Osc 1 spread | Audio / Mono Glide | Audio / Patch gain |
| **Env** | Pitch rise / PM depth | Audio / Cutoff rise | Loop / Trigger chance | Audio / External clock |

- **Audio blends.** Osc A → Filt and Osc A → Env blend from Osc 2 at zero to Osc 1 at full. Halfway is an equal blend. 
- **Phase modulation.** Typically Osc 1 is modulated by Osc 2. Filt A → Osc uses the filter output in place of Osc 2 and sets its own depth. Sending Osc 1 through the filter allows self-modulation. Osc 2 noise below 20 Hz can make the pitch jump between held random values.
- **Ring Modulation.** Ring modulation follows phase modulation. Selected with Osc → Osc conncection B.
- **Wave Folding.** Wavefolding follows ring modulation. Selected with Filt → Osc conncection B.
- **Envelope.** Kbd A → Env triggers the envelope and sets its peak. Env A → Env loops after a note trigger, or starts on its own with Kbd A → Env off or at zero. The loop level controls decay of the audio return across cycles. Env B → Env sets trigger probability and defaults to 100%. A rejected loop cycle is skipped and the loop tries again on the next cycle. The envelope can modulate pitch, PM depth or cutoff with no audio passing through it.
- **Filter.** The filter can vary from low-pass, to band-pass, to high-pass. All can have resonance. Cutoff can be modulated by osc 2 or envelope.
- **Glide and release.** Filt B → Env above zero enables dual-mono glide up to 1 second. Both voices follow the newest held note (or arp step), with one voice on each stereo channel through the effects. Zero or disconnection restores normal polyphony. Osc B → Env varies release around its base time, from roughly ¼× to 4× at full depth.
- **Patch gain.** Filt B → Out trims the entire patch, including effects. Use it to match the gain of presets. The master volume (in Presets) sets your overall listening level.

### Try a filtered keyboard patch

From the startup patch, double-click **Osc → Out** to remove the drone. Then bring up these **A** (circle) routes with dial 4:

1. **Osc → Filt** near full to favour Osc 1.
2. **Filt → Env** at a comfortable level.
3. **Kbd → Env** near full to trigger the envelope.
4. **Env → Out** at a comfortable level.

Play a note and adjust filter cutoff. Add **Env B → Filt** for a cutoff sweep.

## Arpeggiator

Play up to two notes together for polyphony. Press-Hold **three or more notes** to start the arpeggiator. Dials **1, 2, 3, 5, 6 and 7** then control tempo, direction, octave range, Hold, gate and subdivision. Direction choices are Order, Up, Up/Down, Down/Up, Down, Random and Random 2. Dial 4 still edits the connection and the ecoder still navigates the matrix. Gate changes apply from the next arp note. With Hold on, releasing the notes returns the synth controls while the arp keeps playing. Hold two or more notes while it is running to bring back the arp controls.

## Effects

Select an **Out** column cell to set delay and reverb. The ping-pong delay starts in time with the arp and follows its tempo and can be a subdivision or multiple of the clock. The time dial selects **⅛ to 4 arp steps**, with **one step at halfway**. Delay level and feedback share a dial. Reverb has its own level dial.

## Sync
**Sync Out** sends a 2 PPQN clock. To follow an external pulse clock, connect it to **Sync In**, enable with **Env B → Out**, and turn the level above halfway. An **E** beside the arp BPM confirms lock. The arp, delay and Sync Out follow the external tempo. They return to the internal tempo when the clock is lost or the route is switched off. External detection starts off at power-on.

## Presets and Random

Hold the encoder to open **Presets**. Select a factory or user slot, click, then choose **LOAD**. User slots also offer **SAVE**. With Arp Hold on, a saved patch includes up to 12 held pitches and restarts the pattern on recall.

Click **Random** in the factory column to generate a patch immediately.

To rename a saved user slot, open USB Serial at **115200 baud** in the Arduino IDE and send **rename 3 NewName**. Use slot numbers 1–11 and up to seven letters, digits or spaces. Saving again keeps the name. To rename a factory preset, edit its quoted name in **factoryPresetOverrides** in the sketch, then build and upload (access to source code required).

## MIDI

The sProject board has MIDI In and out via TRS type A connectors. MIDI notes and expression default to **channel 1**. The Matrix Mini responds to pitch bend, velocity, aftertouch and mod wheel. Expression uses the relevant B routes in the table. With the arp idle, up to two held notes sound together. Each voice responds to its note velocity, and the strongest held key pressure controls shared aftertouch modulation.

Use **channel 1** for matrix levels and **channel 2** for clicks. Channel 1 selects the matching cell and adjusts its focused A/B level with pickup. On channel 2, each message with value **127** selects and clicks the cell.

| From ↓ / To → | Osc | Filt | Env | Out |
| --- | --- | --- | --- | --- |
| Kbd | 16 | 17 | 18 | 19 |
| Osc | 20 | 21 | 22 | 23 |
| Filt | 24 | 25 | 26 | 27 |
| Env | 28 | 29 | 30 | 31 |

On **channel 1**, CCs **32–37** set **tempo, direction, octave range, Hold, gate time and subdivision**, in that order. CC32 scales linearly from 40 BPM at 0 to 300 BPM at 127. The tempo dial picks up the new setting before it takes over. An external clock, when locked, controls playback tempo and CC32 sets the internal fallback. On channel 1, Hold switches on at values 64–127. On **channel 2**, CC35 switches Hold **on at 127** and **off at 0**. These controls also work while the arp panel is hidden.

### Controller feedback

Loading a preset sends its control values over MIDI; turning a panel dial sends its updated value. Channel 1 uses the same CC16–37 assignments plus:

| CC | Feedback |
| --- | --- |
| 7 | Master volume |
| 38–40 | Keyboard octave, key, scale |
| 41–46 | Osc 1 then Osc 2: octave, fine tune, waveform |
| 47–49 | Filter cutoff, resonance, type |
| 50–52 | Envelope attack, sustain, decay/release |
| 53–55 | Delay time, delay level, reverb |
| 56–71 / 72–87 | A / B connection levels, row-major |
| 88–103 | Cell state: 0 off, 1 A, 2 B, 3 both/A focused, 4 both/B focused |

Channel 2 CC35 reports Hold as 0/127. The extra assignments are output feedback only. The preset messages are sent progressively to avoid blocking playback.

## If you hear no sound

If you hear silence, check master volume and patch gain, then trace each audio send from an oscillator to Out. A filter or envelope needs an audio input as well as an output. If the path goes through Env, ensure **Kbd A → Env** up, play a note and check **Env B → Env** trigger probability. If a dial still seems inactive, sweep through its pickup point.