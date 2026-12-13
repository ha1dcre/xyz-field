# XYZ for OP-1 Field

XYZ is a pattern sequencer for the OP-1 Field. Eight scenes link patterns across eight tracks. Each track has eight patterns with their own length and clock division, up to 64 steps per pattern. Each track can keep a captured sound from the Field browser. The screenshots show XYZ running in the OP-1 Field emulator.

![Standard Steps view with sixteen numbered steps](images/steps.png)

## Install through Open Field

You need an OP-1 Field on OS **1.7.3** with **Open Field** installed. XYZ was checked on an OP-1 Field and in the OP-1 Field emulator. For a first-time Open Field installation, follow the project guide. [Open Field guide](https://github.com/LaP0573/open-field/blob/main/docs/guide.md)

1. [Download XYZ](https://github.com/ha1dcre/xyz-field/releases/latest/download/XYZ.pack).
2. Turn on the OP-1 Field normally and connect it to your computer with a USB data cable.
3. In Chrome, open the installer and click **Connect**. Under **Packs**, use **+** to add `XYZ.pack`. [Open Field installer](https://lap0573.github.io/open-field/)
4. Send the changes, confirm with **T1** on the OP-1 Field, and wait for it to restart.
5. Press **Synth** or **Drum**. Hold **Shift** and press **Sequencer**. Choose **XYZ** with **Blue** and confirm with **Sequencer**. The OP-1 Field saves the selection separately for Synth and Drum.

Keeping the same filename lets the installer replace the previous `XYZ.pack`. If you still have `patterntracks.pack` installed, mark it for removal in the same installer session.

## Help and display size

| Gesture | What happens |
| --- | --- |
| Tap **Help** and release | Open the manual at the current XYZ editor. Tap again to return to the same editor. |
| Hold **Help** for **0.6 seconds** | Switch the size as soon as the hold registers. Release Help and keep editing. Hold again to switch back. |

Every word on XYZ's screens is set in the OP-1 Field's own letters, and no two words ever overlap. XYZ starts in the standard layout. Large text stays active as you move between XYZ pages and tape projects during the session. **Steps**, **Piano Roll**, and **Pattern View** show eight steps at a time in large text. Pattern View still shows all eight tracks, and your pattern keeps its full length.

![Large Steps view of the same track, showing steps 1–8 and the selected note and hold](images/steps-large.png)

The four page tabs sit at the top of the screen. Under them, on the right, an orange line appears only when something needs attention: **DSP OFF**, **TAPE OFF**, **SAVE ERROR**, **REC**, **SOLO** with the track number, **ARMED**, a queued scene such as **SCENE > 3**, or **TEMP SAVE**.

## Make your first pattern

1. Open **T1 Steps** and select a track with the **1–8** sound-slot buttons.
2. **Preview** lets you try notes and chords. To place what you just played without recording, click **Gray**: the knob reads **SET NOTE** and puts the last note or chord on the selected step. Press **REC** to write notes as you play them. With playback stopped, releasing the last key saves the step and advances. During playback, **Live Rec** writes to the running step. When recording is enabled, **Shift + keyboard** adds notes to the current step. Press **REC** again or **STOP** to return to Preview.
3. Use **← / →** to step back or forward. Hold **Shift** and press a button in the top row to jump directly within the current bank. **Synth–Mixer** select steps 1–4, **T1–T4** select 5–8, and **sound slots 1–8** select 9–16.
4. Turn **Orange** to hold a chord across multiple steps. Click **Orange** to audition the step. When the pattern is longer than one screen, **Blue** reads **NEXT PAGE**: click it to advance one screen of steps, sixteen in the standard layout or eight in large text.
5. Press **Play**. To hear one track, hold its **1–8** sound-slot button and press **Play**. Release both buttons and press **Play** again to return to the current mixer settings. Tap **Scissors** to clear one step or hold and release it to clear the pattern. Press **Drop** to undo.

### Held notes and track rate

A line under the Steps grid shows how far a held note continues, even over a page change or around the pattern loop. The selected step's line is amber. **Hold** shows the duration in steps. For a chord, it shows the longest note. For example, **15.75** is 15 steps and three quarters. The display also reads lengths from patterns you have already recorded.

![Steps with a live-recorded chord and Hold at 15.75 steps](images/step-holds.png)

In **Steps**, hold **Shift** and turn **Blue** to set **Rate**. Turn left for **1/4** (one step per beat) or **1/2** (one step every two beats). The rate belongs to the selected track's pattern. The other tracks keep playing at their own rates.

![Steps with Shift held and Rate set to 1/2](images/slow-rate.png)

### Piano Roll

In **T1 Steps**, press **T1** again to open the current track’s piano roll. Press **T1** to return. The outlined cell selects a pitch and step. Notes stacked in a column form a chord. A bar extending to the right shows a held note.

![Piano Roll with the selected pitch and its duration in quarter-step units](images/piano-roll-length.png)

| Control | Action |
| --- | --- |
| Turn **Blue** or press **← / →** | Move the cursor in time. |
| Turn **Ochre** | Move the cursor up or down by pitch. |
| Click **Gray** | Add or remove the note at the outlined cell. |
| Turn **Gray** | Set the velocity of the selected note. |
| Turn **Orange** | Set the selected note’s duration in quarter-steps. Set **8** for two steps or **16** for four. |
| Click **Orange** | Audition the step. |

Play the keyboard in **Preview** to try notes. Press **REC** to enter notes or chords from the keyboard. Each pitch in a chord can have its own velocity and duration. Hold **Shift** and turn **Blue** to change the track’s grid division.

### Record, edit bars and generate rhythms

In **Steps** or **Pattern View**, press **Shift + Help**. Turn blue to choose a tool.

- **Record**. Turn ochre to choose **Grid**, **50%** snap or **Played** timing. From stopped, click orange for a four-beat count-in and play your phrase. Stop to finish. Overlapping notes keep their own start and release. A step holds up to five pitches. Click grey to toggle step audition while scrubbing.
- **Bar Edit**. Turn ochre to select a bar. Click grey to insert a duplicate immediately after it, turn grey to transpose, or use the arrows to swap adjacent complete bars. A pattern can hold 64 steps. Click orange to return.
- **Rhythm**. Open it directly with an **Ochre click** in Pattern View. Turn **Ochre** for the number of hits and **Gray** to rotate them. Use **1–8** to toggle individual steps and **← / →** to change banks. Play to hear the preview, click **Orange** to keep it or click **Blue** to restore the previous rhythm.

![Live Rhythm editor with hits, rotation and the eight step buttons](images/rhythm.png)

### Random Steps

![Random Steps on a drum track](images/random.png)

In **T1 Steps**, hold **Shift** and click **Gray** to generate a rhythm for the selected track. Melodic sounds use single notes from the current root and scale. On drum kits the roll uses different playable pads, including imported Drum Sampler kits. An individual drum sound or WAV one-shot stays on that sound. Press **Drop** to undo the roll.

## Sounds, samples, and scales

![Sound page with direct access to the Synth and Drum browsers](images/sound.png)

Open **T2 Sound** and select a track. Click **Blue** to open the Synth browser or **Orange** to open the Drum browser. Both include sampler presets. In the OP-1 Field browser, use **Blue** for the category and **Ochre** for the preset. Play the keyboard to audition the sound, then press **Sequencer** to assign it to the XYZ track.

The capture screen shows the destination track, the current note or drum pad, and the save stage. Wait for **Sound assigned to track** before auditioning the capture.

![Synth capture in progress with the destination track and note counter](images/capture-progress.png)

XYZ imports sampler presets and keeps pad settings for supported drum kits. Captured native synths use six sampled pitches with roughly two seconds of audio each. XYZ waits for the previous sound to decay before sampling the next pitch. Sustaining sounds use a crossfaded loop when you hold a note. Choose an older captured synth again in the browser to replace its shorter recording.

- **Sound** plays one chromatic note per key. Hold **Shift** to audition and set the scale or chords. **Blue** selects the key, **Ochre** selects the scale, and **Gray** switches between `NOTE`, `TRIAD`, and `SEVENTH`.
- Click **Gray** to open the built-in sounds and details. In **Sound**, hold **Shift** and click **Orange** to open the WAV slots. For WAV slots, **Ochre**, **Gray**, and **Orange** adjust attack, decay, and release when turned.

### Slice a WAV on one track

1. Put your WAV in **XYZ Samples** as `sample1.wav` through `sample8.wav`. Use 16-bit PCM WAV at 44.1 kHz, up to two seconds per file.
2. On the track you want to slice, open **Sound**, hold **Shift**, and click **Orange**. Turn **Blue** to choose the WAV slot.
3. Click **Orange** to turn on **Slice**. The waveform shows 16 equal divisions. Play the first 16 chromatic keys to trigger them. Use **Steps** or **Piano Roll** to sequence them.
4. Click **Orange** again to return to one-shot playback. Enabling Slice on another track moves the slice assignment there.

![WAV details showing the waveform split into 16 playable slices](images/wav-slices.png)

### Switch between the native and captured patch

In **T2 Sound**, choose a track and click **Gray** to open **Details**. When the track has captured audio, click **Ochre** to switch between **Use Live** and **Use Capture**. The saved patch remains available after changing the playback source or restarting the device. The switch applies to the selected pattern.

**Live** follows the Field's active Synth or Drum patch, with its native synthesis and modulation. For a live pad, load the pad in the Field's Synth browser and enter XYZ from Synth mode. Other XYZ tracks can keep playing their own captured sounds.

With Open Field base 0.41 or newer, XYZ tracks set to a native Field sound other than the one the unit is on also play live, up to two such sounds at once. A third one stays silent. On an older base, those tracks play only from their capture.

## Step Locks, Commands, and Live Fill

![XYZ Step Commands showing Stutter on step 9 and direct step selection](images/commands.png)

Hold **Shift + a step button in the top row** to open **Step Locks**. Click **Blue** to open **Step Automation**, where you can adjust sample start, pitch, low-pass cutoff, and FX wet mix. **Shift** shows timing and conditions. Hold **Shift + Step** and press **← / →** to nudge the note earlier or later.

- Hold **Shift** and click **Orange** to open **Step Commands**. Use the top row or arrows to select a step in the menu. Turn **Blue** to choose the command and **Ochre** to set its probability. Click **Gray** to clear it. Hold **Shift** and click **Blue** to change banks, or click **Blue** to go back.
- **Reverse** flips playback direction each time it triggers. **Forward** sets playback to forward. **Stutter** retriggers the step. Hold **Shift + Scissors** to apply the selected Live Punch.
- **Shift + Play** enables Fill while **Play** is held. When a step is nudged early, its note, command, and FX wet mix all check the Fill state at the earlier trigger time.

## Performance FX

Press **T4** for **Mix**, then click the blue knob labeled **Perform**. Sound-slot keys **1–8** choose the instrument. The piano keyboard still plays it. Hold a pad to apply it and turn orange to change its setting. If you hold two pads, the last one wins. Releasing it returns to the first.

The active pad shows its current setting while you turn **Orange**.

![Perform with Stutter held and its current repeat count](images/perform-held.png)

### Bank A · rhythm and playback

![Bank A with Reverse held on track 1](images/perform-a.png)

| Pad | What you hear | Orange |
| --- | --- | --- |
| T1 · Roll | Retriggers the current programmed hit or chord. Rests stay silent. | 2, 3, 4 or 8 hits per active step |
| T2 · Reverse | Repeats the recent audio backwards while the pattern continues. In **Step Order**, notes walk backwards and rejoin the arrangement on release. | 1/8, 1/16 or 1/32 note of audio, then Step Order |
| T3 · Stutter | Repeats the last played step or chord, including across rests. | 2, 4, 8 or 16 hits per step, up to one hit per clock tick |
| T4 · Slice | Loops the instrument’s recent stereo audio, including its track effect. | 1/16, 1/32, 1/64 or 1/128 note |

### Bank B · pitch and tone

![Bank B with Crush set to 4 bits](images/perform-b.png)

Click the **ochre knob** in Perform to switch between banks A and B. The same click works in Tape's FX layer. In bank B, hold a pad and turn **orange** to choose its setting.

| Bank B pad | Effect | Orange knob |
| --- | --- | --- |
| T1 · Pitch | Shifts the playing stereo sound, including sustained notes. | −12, −7, +7 or +12 semitones |
| T2 · Crush | Reduces bit depth. | 12, 8, 6 or 4 bits |
| T3 · Saturate | Adds soft-clipping drive. | +3, +6, +12 or +18 dB |
| T4 · Filter | Rolls off high frequencies with a low-pass filter. | 6 kHz, 2 kHz, 800 Hz or 250 Hz |

### All tracks at once

![Perform with ALL selected: the pads play on every track](images/perform-all.png)

Press the selected instrument's key **1–8** again and the header reads **ALL**. The pads now play on every track at once. **Roll** and **Stutter** repeat each track's own steps. **Reverse**, **Slice** and bank B work on the summed output, as one effect on the whole mix. Latch, fills on the bar and Vary work as on one track. FX REC is off under ALL. Press the same key again, or any other track key, to return to one track.

### Latch, fills and variation

| In Perform | What it does |
| --- | --- |
| Click **Orange** | **Latch**: a pad keeps playing after you release it. Tap the latched pad again to release it. |
| **Shift + T1–T4** | **Fill on the bar**: queues the pad for the end of the bar. It plays up to the next downbeat. Press the same pad again to cancel. The status line shows **Fill queued**, then **Fill playing**. |
| **Shift + click Orange** | **Fill Mode** lets you queue a fill with a single pad press. Repeat the gesture to return to momentary pads. |
| Turn **Blue** | **Fill length**: 1/8, 1/4 or 1/2 note before the downbeat. |
| Turn **Gray** | **Vary**: off or 1–7. A hit may swap with another hit from the same place in the beat, and now and then plays a two-hit roll. |
| Turn **Ochre** | **Vary seed**: 1–16. The same seed gives the same variation, and it repeats every four passes. |

Vary and its seed are saved with each track.

Bank B works on XYZ instruments, samples and captured patches. For a live native Field sound, open **T2 Sound → Details** and click **Ochre** for **Use Capture**. Both banks use the same per-track FX lane. One pad plays at a time on each track.

**Try Stutter in Bank A.** Start a drum pattern with a snare and a few rests. Select the snare track, hold **T3**, turn orange, and release on the downbeat. With **FX REC OFF**, you can audition fills freely.

**Keep it.** Click **Gray** to arm **FX REC**, then play the pads during playback. XYZ stores the held effect and its amount at quarter-step resolution in that track’s playing pattern. Click **Gray** again or stop to finish. **Drop** undoes the pass and **Shift + Drop** redoes it. **Shift + Scissors** clears the current FX lane. The strip shows which steps contain FX. The saved gestures also play back after leaving the page. A different track selection disarms FX recording.

**Play it on Tape.** Enable Tape chords with **Shift + Help**, then click the orange knob beside **FX** to enter the pads. The compact header shows **FX** or **FX REC**. While in this mode T1–T4 are pads. **Shift + T1–T4** queues a fill and **CUE** shows it is waiting. Click **Blue** to return the pads to Tape track selection. **Shift + 1–8** selects the XYZ instrument, **Gray** arms the FX lane, and native **REC + Play** records audio to Tape.

**Reverse and Slice sources.** Local instruments, samples and captured patches provide stereo audio. A live native Field patch uses Step Order for Reverse. Use its capture in Sound for backwards audio or Slice. Previously recorded Reverse gestures keep their original step-direction behavior.

## Scenes and projects

![The first eight piano keys launch and select scenes](images/scenes.png)

Open **T3 Scenes**. The first eight chromatic keys launch scenes 1–8. While the sequencer is playing, the scene change takes effect at the next bar. Hold **Shift** and press a key to select a scene for editing.

### Edit from Pattern View

![The editable Pattern View with an outlined step cursor and independent lengths across eight tracks](images/pattern-view.png)

Press **T3** again to open the grid. The white outline marks the selected step.

- **1–8** selects a track. Turn **Gray** or use **← / →** to move step by step, including across a bank boundary. Hold **Shift** and press a top-row button to jump to a step in the current bank. **Blue** switches banks.
- Click the gray **STEP ON/OFF** control to toggle the selected step. **Scissors** clears it and **Drop** undoes a clear. Press **REC** to enter notes and chords in the grid, or play the keys in **Preview** to audition.
- Turn **Ochre** to set the selected track’s pattern length. Click it to open the live **Rhythm** editor.
- Click **Orange** to open or close Step Commands in the grid. **Blue** picks the command, **Ochre** sets its chance, and **Gray** sets Stutter repeats. Click **Gray** to clear the command. Use the arrows or **Shift + top row** to move the cursor while editing commands.
- Press **T1** to open the full Steps screen at the current cursor. Press **T3** to return to the Scenes controls.

### Arrange and save scenes

In **Scenes**, turn **Blue** to select the track's pattern, **Gray** to select the next scene, and **Orange** to set the number of bars before the change. Click **Gray** to enable per-scene mutes and FX wet levels. To copy a scene, hold **Shift** and press **Lift**, then press the target piano key. The copy is selected for editing and keeps independent patterns, locks, and scene mix. Press **Lift** again to cancel the target selection.

Each tape has its own XYZ bank. XYZ saves after a short pause. Press **Shift + Rec** to save immediately. In **Scenes**, hold **Shift** and click **Ochre** to create a temporary checkpoint. Hold **Shift** and click **Orange** to restore it. Unsaved changes are saved when you create the checkpoint, and the checkpoint itself is kept as a small file beside the tape's bank. In this mode, **Shift + Rec** commits the changes.

### Save and load sequences

In **T3 Scenes**, click **Blue** to open **Sequences**. Each slot holds an arrangement with its tracks, patterns, scenes, sound assignments and mix.

![Sequences library with four This Tape slots and four Shared slots](images/library.png)

| Keys | Slots | When to use them |
| --- | --- | --- |
| **1–4** | **This Tape** | Save up to four alternate arrangements for the current tape project. |
| **5–8** | **Shared** | Save up to four arrangements you can recall from any tape on this Field. |

Choose a slot with its key, the arrows or the blue encoder. Click **Gray** to save. Click it again to confirm an overwrite. To load, stop playback, click **Ochre**, then click it again to confirm. Click **Orange** to return to Scenes.

Loading copies the sequence into the current working arrangement and keeps the destination tape’s audio, cue and routing. Subsequent edits autosave with that tape. To change the original slot, explicitly save it again. In a temporary checkpoint session, **Shift + REC** commits the working edit.

Shared slots appear under **XYZ Sequences** as `sequence-01.xyz` through `sequence-04.xyz`. They reference the device’s captured sounds and WAVs. When transferring a sequence to another Field, include those sounds. If you have upper shared slots from an earlier test build, click **Blue** in the library to open **Old Slots** and recall them.

## Mix, effects, and recording

![The mixer with track 2 soloed](images/mix.png)

![XYZ recording screen showing eight passes and the Tape overwrite warning](images/tape-route.png)

In **T4 Mix**, turn **Blue** for track level and **Ochre** for pan. Press **Shift + 1–8** to mute tracks. Click **Ochre** to solo the selected track, then click again on that track to clear solo. Solo is a monitoring control and Tape records using the selected routing mode. Click **Orange** to open Track FX. Turn **Blue** to pick an effect and **Ochre** for its wet level.

Each strip shows the track's live level meter next to its level setting. The meter turns orange when the track reaches the output's clipping point. To duck a track, select it, hold **Shift** and turn **Blue** to choose the track that pushes it down. Turn **Ochre** with **Shift** for the depth, from 1 to 7. The ducked track dips by up to seven eighths while the other track plays, and its strip shows the dip in amber.

Press **REC** in **Mix** or click **Gray** to open **Record to Tape**. Turn the first encoder (**Blue**) to select the recording mode.

| Mode | What goes to Tape |
| --- | --- |
| **Selected** | The full XYZ mix goes to the currently selected Tape track. |
| **Groups** | The selected Tape track receives the XYZ tracks assigned to it. Press **1–8** to pick an XYZ track and turn **Gray** to set its destination. |
| **Separate** | XYZ records eight passes, one Tape track at a time. XYZ tracks 1–8 go to Tape tracks 1–8. Each pass overwrites the audio in its recorded range. |

Turn **Ochre** to set **Free** or **1, 2, 4, 8, 16, 32, 64, 128, or 256 bars**. The take has to fit on the remaining Tape. Click **Ochre** to save the stopped playhead position as a cue. Click **Orange** to return to the cue.

- **Selected or Groups** — Open **Tape**, select the destination, hold **REC**, and press **PLAY**. With Open Field’s **8 tracks** pack installed, **Tape + T1–T4** selects destinations 5–8. Use the same cue between groups when you want the recordings to line up.
- **Separate** — Install Open Field’s **8 tracks** pack and turn Tape loop off. Stay in XYZ’s **Record to Tape** window, hold **REC**, and press **PLAY**. The window shows **Start 8 Passes**. Each pass starts at the saved cue, or at the current playhead if you have no cue. Tape shows the current pass and destination during the take. In **Free**, press **STOP** to end the first pass and set the duration for the next seven. Press **STOP** again to cancel the batch. With a fixed length, **STOP** cancels the batch immediately.

If **Separate** is saved and you start recording directly in **Tape**, Tape records the full XYZ mix to the selected track. Press **STOP** to end that take.

With **XYZ** selected and enabled for the active instrument, **PLAY** on Tape runs the pattern alongside the Tape. Switching the sequencer off or choosing a different sequencer stops XYZ. Your patterns stay saved with the project.

### Play chords directly on Tape

1. Enable XYZ in the sequencer slot, open Tape, and press **Shift + Help**. **CH7**, for example, means the keyboard plays XYZ track 7.
2. Hold **Shift** and press a sound-slot key **1–8** to choose the XYZ instrument. The regular Tape track controls still select the recording destination.
3. Press **Play** to run the arrangement. On pitched tracks the white keys play scale chords and the black keys play single notes. On drum, kit and one-shot tracks each key plays its own pad, as on XYZ's keyboard. The chord name appears beside the XYZ track number. Choose the root, scale and chord type in XYZ Sound with **Shift** and the first three knobs.
4. To print the arrangement and your live playing together, choose **Selected** in XYZ's recording window. On Tape choose the destination, hold **REC**, and press **Play**. **Stop** ends the take. Playing on Tape leaves your pattern steps alone.
5. Press **Shift + Help** again to return to the regular Tape keyboard.

## Help and troubleshooting

![XYZ Help showing four mixer shortcuts](images/help.png)

Tap **Help** to open or close the guide for the current editor. **T1–T4** select a topic. Turn **Blue** or use **← / →** to read the next page. In the standard layout, clicking **Gray** changes the manual’s text size. Holding **Help** changes the size throughout XYZ.

![Large-text Help showing two step-entry instructions with their physical controls](images/help-large.png)

- **No sound** — Check the track in the mixer and audition it on **Sound**. If XYZ displays `DSP OFF`, check that the pack loaded and that your Open Field base is compatible.
- **Sound budget** — v31 reserves 24% less DSP at startup than v30. XYZ loads WAV slots as needed. The available budget also depends on the other sound packs installed.
- **An effect goes dry** — `FX DRY` marks tracks where XYZ temporarily bypasses the track effect under high load. The mixer displays DSP load and voice count.
- **Back up a project** — Back up the tape and its XYZ data under `user/pf/patterntracks/`. Include **XYZ Sequences** for shared slots and **XYZ Samples** for custom WAVs.
- **Remove the pack** — Click **Remove** next to XYZ in the Open Field installer and confirm on the OP-1 Field. The data folders stay on the device.

## Download and licensing

Download the illustrated guide for offline use. [Download XYZ Manual](https://github.com/ha1dcre/xyz-field/releases/latest/download/XYZ-Manual.zip)

This repository hosts the manual and public pack download. The XYZ source code is private. Install Open Field separately as the pack runtime. [Open Field and its license](https://github.com/LaP0573/open-field)

## Dense patterns

XYZ v32 reduces processing work in busy patterns and keeps the 67,000-cycle reservation. On **Sound**, press **T2** again to open or close Details. Grey click is also available.
