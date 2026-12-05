# XYZ for OP-1 Field

XYZ is a pattern sequencer for the OP-1 Field. Eight scenes link patterns across eight tracks. Each track has eight patterns with their own length and clock division, up to 64 steps per pattern. Each track can keep a captured sound from the Field browser. The screenshots show XYZ running in the OP-1 Field emulator.

![Standard Steps view with sixteen numbered steps](images/steps.png)

## Install through Open Field

You need an OP-1 Field on OS **1.7.3** with **Open Field** installed. XYZ was tested in the emulator with **Open Field 0.31 / Base 49**. For a first-time Open Field installation, follow the project guide. [Open Field guide](https://github.com/LaP0573/open-field/blob/main/docs/guide.md)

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

XYZ starts in the standard layout. Large text stays active as you move between XYZ pages and tape projects during the session. **Steps**, **Piano Roll**, and **Pattern View** show eight steps at a time in large text. Pattern View still shows all eight tracks, and your pattern keeps its full length.

![Large Steps view of the same track, showing steps 1–8 and the selected note and hold](images/steps-large.png)

## Make your first pattern

1. Open **T1 Steps** and select a track with the **1–8** sound-slot buttons.
2. **Preview** lets you try notes and chords. Press **REC** to write them into the pattern. With playback stopped, releasing the last key saves the step and advances. During playback, **Live Rec** writes to the running step. When recording is enabled, **Shift + keyboard** adds notes to the current step. Press **REC** again or **STOP** to return to Preview.
3. Use **← / →** to step back or forward. Hold **Shift** and press a button in the top row to jump directly within the current bank. **Synth–Mixer** select steps 1–4, **T1–T4** select 5–8, and **sound slots 1–8** select 9–16.
4. Turn **Orange** to hold a chord across multiple steps. Click **Orange** to audition the step. Click **Blue** to advance one screen of steps, sixteen in the standard layout or eight in large text.
5. Press **Play**. To hear one track, hold its **1–8** sound-slot button and press **Play**. Release both buttons and press **Play** again to return to the current mixer settings. Tap **Scissors** to clear one step or hold and release it to clear the pattern. Press **Drop** to undo.

### Piano Roll

In **T1 Steps**, press **T1** again to open the current track’s piano roll. Press **T1** to return. The outlined cell selects a pitch and step. Notes stacked in a column form a chord. A bar extending to the right shows a held note.

![Piano Roll showing several pitches starting together and extending across four steps](images/piano-roll.png)

| Control | Action |
| --- | --- |
| Turn **Blue** or press **← / →** | Move the cursor in time. |
| Turn **Ochre** | Move the cursor up or down by pitch. |
| Click **Gray** | Add or remove the note at the outlined cell. |
| Turn **Gray** | Set the step’s velocity. |
| Turn **Orange** | Set how many steps the note or chord holds. |
| Click **Orange** | Audition the step. |

Play the keyboard in **Preview** to try notes. Press **REC** to enter notes or chords from the keyboard. Notes on the same step share their velocity and hold.

### Random Steps

![Random Steps on a drum track](images/random.png)

In **T1 Steps**, hold **Shift** and click **Gray** to generate a rhythm for the selected track. Melodic sounds use single notes from the current root and scale. On drum kits the roll uses different playable pads, including imported Drum Sampler kits. An individual drum sound or WAV one-shot stays on that sound. Press **Drop** to undo the roll.

## Sounds, samples, and scales

![Sound page with direct access to the Synth and Drum browsers](images/sound.png)

Open **T2 Sound** and select a track. Click **Blue** to open the Synth browser or **Orange** to open the Drum browser. Both include sampler presets. In the OP-1 Field browser, use **Blue** for the category and **Ochre** for the preset. Play the keyboard to audition the sound, then press **Sequencer** to assign it to the XYZ track.

XYZ imports sampler presets and keeps pad settings for supported drum kits. Captured native synths use six sampled pitches with roughly two seconds of audio each. XYZ waits for the previous sound to decay before sampling the next pitch. Sustaining sounds use a crossfaded loop when you hold a note. Choose an older captured synth again in the browser to replace its shorter recording.

- **Sound** plays one chromatic note per key. Hold **Shift** to audition and set the scale or chords. **Blue** selects the key, **Ochre** selects the scale, and **Gray** switches between `NOTE`, `TRIAD`, and `SEVENTH`.
- Click **Gray** to open the built-in sounds and WAV slots. Put your own one-shots in **XYZ Samples** as `sample1.wav` through `sample8.wav`. Use 16-bit PCM WAV at 44.1 kHz, up to two seconds per file. For WAV slots, **Ochre**, **Gray**, and **Orange** adjust attack, decay, and release.

### Switch between the native and captured patch

![Sound Details showing a native synth and the captured patch saved on the track](images/live-capture.png)

In **T2 Sound**, choose a track and click **Gray** to open **Details**. When the track has captured audio, click **Ochre** to switch between **Use Live** and **Use Capture**. The saved patch remains available after changing the playback source or restarting the device. The switch applies to the selected pattern.

**Live** follows the Field's active Synth or Drum patch, with its native synthesis and modulation. For a live pad, load the pad in the Field's Synth browser and enter XYZ from Synth mode. Other XYZ tracks can keep playing their own captured sounds.

## Step Locks, Commands, and Live Fill

![XYZ Step Commands showing Reverse and direct step selection](images/commands.png)

Hold **Shift + a step button in the top row** to open **Step Locks**. Click **Blue** to open **Step Automation**, where you can adjust sample start, pitch, low-pass cutoff, and FX wet mix. **Shift** shows timing and conditions. Hold **Shift + Step** and press **← / →** to nudge the note earlier or later.

- Hold **Shift** and click **Orange** to open **Step Commands**. Use the top row or arrows to select a step in the menu. Turn **Blue** to choose the command and **Ochre** to set its probability. Click **Gray** to clear it. Hold **Shift** and click **Blue** to change banks, or click **Blue** to go back.
- **Reverse** flips playback direction each time it triggers. **Forward** sets playback to forward. **Stutter** retriggers the step. Hold **Shift + Scissors** to apply the selected Live Punch.
- **Shift + Play** enables Fill while **Play** is held. When a step is nudged early, its note, command, and FX wet mix all check the Fill state at the earlier trigger time.

## Scenes and projects

![The first eight piano keys launch and select scenes](images/scenes.png)

Open **T3 Scenes**. The first eight chromatic keys launch scenes 1–8. While the sequencer is playing, the scene change takes effect at the next bar. Hold **Shift** and press a key to select a scene for editing.

### Edit from Pattern View

![The editable Pattern View with an outlined step cursor and independent lengths across eight tracks](images/pattern-view.png)

Press **T3** again to open the grid. The white outline marks the selected step.

- **1–8** selects a track. Turn **Gray** or use **← / →** to move step by step, including across a bank boundary. Hold **Shift** and press a top-row button to jump to a step in the current bank. **Blue** switches banks.
- Click the gray **STEP ON/OFF** control to toggle the selected step. **Scissors** clears it and **Drop** undoes a clear. Press **REC** to enter notes and chords in the grid, or play the keys in **Preview** to audition.
- Turn **Ochre** to set the selected track’s pattern length.
- Click **Orange** to open or close Step Commands in the grid. **Blue** picks the command, **Ochre** sets its chance, and **Gray** sets Stutter repeats. Click **Gray** to clear the command. Use the arrows or **Shift + top row** to move the cursor while editing commands.
- Press **T1** to open the full Steps screen at the current cursor. Press **T3** to return to the Scenes controls.

### Arrange and save scenes

In **Scenes**, turn **Blue** to select the track's pattern, **Gray** to select the next scene, and **Orange** to set the number of bars before the change. Click **Gray** to enable per-scene mutes and FX wet levels. To copy a scene, hold **Shift** and press **Lift**, then press the target piano key. The copy is selected for editing and keeps independent patterns, locks, and scene mix. Press **Lift** again to cancel the target selection.

Each tape has its own XYZ bank. XYZ saves after a short pause. Press **Shift + Rec** to save immediately. In **Scenes**, hold **Shift** and click **Ochre** to create a temporary checkpoint. Hold **Shift** and click **Orange** to restore it. In this mode, **Shift + Rec** commits the changes.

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

Press **REC** in **Mix** or click **Gray** to open **Record to Tape**. Turn the first encoder (**Blue**) to select the recording mode.

| Mode | What goes to Tape |
| --- | --- |
| **Selected** | The full XYZ mix goes to the currently selected Tape track. |
| **Groups** | The selected Tape track receives the XYZ tracks assigned to it. Press **1–8** to pick an XYZ track and turn **Gray** to set its destination. |
| **Separate** | XYZ records eight passes, one Tape track at a time. XYZ tracks 1–8 go to Tape tracks 1–8. Each pass overwrites the audio in its recorded range. |

Turn **Ochre** to set **Free** or **1, 2, 4, 8, 16, 32, 64, 128, or 256 bars**. The take has to fit on the remaining Tape. Click **Ochre** to save the stopped playhead position as a cue. Click **Orange** to return to the cue.

- **Selected or Groups** — Open **Tape**, select the destination, hold **REC**, and press **PLAY**. With Open Field’s **8 tracks** pack installed, **Tape + T1–T4** selects destinations 5–8. Use the same cue between groups when you want the recordings to line up.
- **Separate** — Install Open Field’s **8 tracks** pack and turn Tape loop off. Hold **REC** and press **PLAY** from **Record to Tape** or from **Tape**. All eight passes start at the same position. In **Record to Tape**, this is the saved cue if you set one. In **Tape**, this is the current playhead. In **Free**, press **STOP** to end the first pass and set the duration for the next seven. Press **STOP** again to cancel the batch. With a fixed length, **STOP** cancels the batch immediately.

With **XYZ** selected and enabled for the active instrument, **PLAY** on Tape runs the pattern alongside the Tape. Switching the sequencer off or choosing a different sequencer stops XYZ. Your patterns stay saved with the project.

## Help and troubleshooting

![XYZ Help showing four mixer shortcuts](images/help.png)

Tap **Help** to open or close the guide for the current editor. **T1–T4** select a topic. Turn **Blue** or use **← / →** to read the next page. In the standard layout, clicking **Gray** changes the manual’s text size. Holding **Help** changes the size throughout XYZ.

![Large-text Help showing two step-entry instructions with their physical controls](images/help-large.png)

- **No sound** — Check the track in the mixer and audition it on **Sound**. If XYZ displays `DSP OFF`, check that the pack loaded and that your Open Field base is compatible.
- **An effect goes dry** — `FX DRY` marks tracks where XYZ temporarily bypasses the track effect under high load. The mixer displays DSP load and voice count.
- **Back up a project** — Back up the tape and its XYZ data under `user/pf/patterntracks/`. Include **XYZ Sequences** for shared slots and **XYZ Samples** for custom WAVs.
- **Remove the pack** — Click **Remove** next to XYZ in the Open Field installer and confirm on the OP-1 Field. The data folders stay on the device.

## Download and licensing

Download the illustrated guide for offline use. [Download XYZ Manual](https://github.com/ha1dcre/xyz-field/releases/latest/download/XYZ-Manual.zip)

This repository hosts the manual and public pack download. The XYZ source code is private. Install Open Field separately as the pack runtime. [Open Field and its license](https://github.com/LaP0573/open-field)
