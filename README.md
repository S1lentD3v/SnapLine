# Snapline 0.5.0

**Record, produce and mix music on Windows.** Snapline is a multitrack music editor. Record vocals and instruments, build beats, play instruments, add effects and export finished songs. It's made to feel simple the first time you open it, and it has the depth for real productions.

---

## What's inside

**Recording**
- Record vocals, guitars or anything you plug in, on as many tracks as your audio interface has inputs.
- A count-in plays before every take.
- Hear yourself while you record, with low delay.
- **Takes:** record a part again and every version is kept. Click or drag in the Takes tab to build the perfect take from the best bits.
- Lyrics pad with a karaoke view while you record.

**Making music**
- Piano roll with note editing, quantise and a **Strum** tool (Alt+S) for realistic chords.
- **Backing Track Generator**: pick one of 14 genres and a mood, and get drums, bass, chords, melodies and more, as editable MIDI that fills your whole song. Change any chord, swap instruments, lock and re-roll parts, follow your song or a melody, or match a reference recording.
- Built-in instruments, including a **Drum Machine** with 16 kits and 33 ready-made patterns (trap, pop, country and more), plus a punchy 808. The acoustic kits play a real recorded drum kit, and Grand Piano is a real recorded grand. **Put in Song** places a pattern as a MIDI clip, so you can change the beat through the song (verse beat, fill, chorus beat...). Or arm the drum track and press Record: the beat, and any pattern changes you make live, are recorded as MIDI.
- Play a **USB or Bluetooth MIDI keyboard**: plug it in (or pair it) any time and it's picked up within seconds. The **sustain pedal**, **pitch-bend wheel** and **mod wheel** (vibrato) work on every instrument, and they're **recorded into your MIDI clips**. See and edit them in the piano roll's Bend / Pedal / Mod lanes.
- No MIDI keyboard? Use your **computer keyboard as a piano** (on by default; Ctrl+K turns it off).
- Load your own **VST3 plugins** (instruments and effects).

**Editing**
- Move, trim, split, fade, copy and duplicate clips. Overlapping clips **crossfade** by themselves.
- **Edit Audio…** (right-click a clip): change pitch and speed, stretch without changing pitch, reverse, normalize, trim silence and more.
- **Stem splitter:** separate a song into vocals, drums, bass and other.

**Effects and mixing**
- Dozens of built-in effects: auto-pitch, EQ, compressor, de-esser, gate, limiter, reverbs, delays, saturation and more. Each one shows a live picture of what it's doing.
- Ready-made **presets** for vocals, guitars, bass, drums, synths and the master.
- **Share codes:** right-click any preset (or your own chain) and choose **Copy Share Code**. Send the code to a friend, and they load it with **Load a preset from a code…**.
- Mixer with buses, sends and sidechain.
- **Automation** for volume, pan and every effect knob, on tracks and the master. Draw it in, or press **Auto Write** and move the controls while the song plays (Touch or Latch).
- **Voice Trainer** for practising singing in tune.

**Export**
- Use your own **VST3 plugins**. The **Plugin Manager** (Effects menu) shows everything installed, which folders are searched, and any plugin that failed to load.
- Export the whole song as WAV, MP3 or FLAC, or every track as its own file (stems). A progress window shows while it works, **Open Folder** takes you straight to the file, and Snapline asks before replacing a file that's already there.

---

## System requirements

- Windows 10 or Windows 11, 64-bit
- A graphics card with DirectX 11 (almost every PC from the last ten years)
- About 110 MB of disk space
- For recording: any microphone or audio interface. Headphones are recommended so the speakers don't echo into the mic.

---

## Installing

1. Unzip **Snapline-0.5.0-Setup.zip**.
2. Run **SnaplineSetup-0.5.0.exe**.
3. Click **Install**. It takes a few seconds and **doesn't need administrator rights**.

Snapline then appears in your **Start menu** (and on your desktop if you left that ticked), and double-clicking a `.snapline` project opens it. A short welcome tour shows you around the first time it starts. You can replay it any time from **Help > Welcome Tour**.

### "Windows protected your PC" / antivirus warnings

Snapline is new and doesn't have a digital signature yet, so Windows SmartScreen, Discord or some antivirus programs may warn about it. This is a known false alarm for new programs from independent developers. It's being worked on for the next update.

If you see the blue **Windows protected your PC** box, click **More info**, then **Run anyway**.

---

## Updating

Download the newer installer and run it. It finds your existing Snapline and offers to **Update**. Your **projects, presets and settings are kept**; only the program files are replaced.

## Uninstalling

Open **Settings > Apps > Installed apps**, find **Snapline** and choose **Uninstall**. Your projects and presets are kept. To remove your settings and presets as well, delete the folder `%LOCALAPPDATA%\Snapline`.

---

## Getting started in one minute

1. Click **New Track** and choose **Vocal / Mic**.
2. Click the input chip under the track name and choose your mic. Watch the meter while you sing, and keep it out of the red.
3. Press **Record** (or Ctrl+R). After the count-in, sing, then press **Space** to stop.
4. Open **Track FX & Presets** at the bottom and click **Presets**. Try *Lead Vocal Bright*.
5. Press **Ctrl+E** to export your song.

No sound? Open **Settings** (the gear at the top right) and pick your audio interface or headphones. Settings also lists the MIDI keyboards Snapline can see.

---

## Handy shortcuts

| Keys | Does |
|---|---|
| Space | Play / stop |
| Ctrl+R | Record |
| Ctrl+S | Save |
| Ctrl+Z / Ctrl+Y | Undo / redo |
| Ctrl+T | New track |
| Ctrl+I | Import audio |
| Ctrl+E | Export |
| S | Split clips at the playhead |
| F | Add an effect |
| P | Piano roll |
| L | Loop on / off |
| Ctrl+K | Computer-keyboard piano on / off |
| Alt+S (piano roll) | Strum the selected chords |
| Middle-click | Delete a clip or note |
| Ctrl+wheel | Zoom |

When an instrument track is selected, letter keys play notes, so use the **Alt** versions of the letter shortcuts (for example Alt+S to split). **Help > Keyboard Shortcuts** lists everything.

---

## Where your files are

- **Projects:** wherever you save them (`.snapline` files). Recordings go in an audio folder next to the project.
- **Settings, presets and the plugin list:** `%LOCALAPPDATA%\Snapline`
- **The program:** `%LOCALAPPDATA%\Programs\Snapline` (unless you chose another folder)

---

## Licences

Snapline uses a few open-source components under permissive licences (miniaudio, dr_libs, Dear ImGui, the VST3 SDK, ONNX Runtime and others). Their notices are in `THIRD_PARTY_NOTICES.txt` and `ONNXRUNTIME_THIRD_PARTY_NOTICES.txt` in the install folder. VST is a registered trademark of Steinberg Media Technologies GmbH.

© 2026 Snapline. All rights reserved.
