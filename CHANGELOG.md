SampQOL Release Notes
=================
SampQOL is a mod for the MPC Sample with firmware 1.3.0.12 or 1.4.0.8.
One SD card works on both: the mod finds the firmware itself.
It starts from the SD card and does not change the stock firmware.
Without the SD card, the MPC starts as stock.

The notes of version 0.1.4.7 show all that SampQOL does differently
from stock 1.3.0. Each later version shows what changed.
See the MANUAL for how to use each function.

A SampQOL project opens on a stock MPC Sample, but the mod functions (more
tracks, submixes, inserts, EQ, mutes) do not work there.
Tested on the MPC Sample with firmware 1.3.0.12 and 1.4.0.8.
Importing SampQOL projects on the MPC One/Live/X is not tested yet.

SampQOL (c) 2026 Snare Bes. All rights reserved. See LICENSE.txt.
Akai Professional, MPC and MPC Sample are trademarks of inMusic Brands, Inc.

Version 0.6.3 (28 December 2026)
--------------------------------

All changes since version 0.6.2.

CHANGED

- Layer page: turn K2 to Stack and back to Velocity, and the velocity
  ranges from before Stack come back (for example the order of a kit).
  Velocity wrote the default ranges.

FIXED

- Keygroup tracks: Polyphony (K1) and Trigger (K2) on the Play page change
  all keygroups of the track. They changed only the first keygroup, so
  notes in the other keygroups kept the old value (GitHub #174).
- Layer page: SHIFT + B3 (Play) in Cycle or Random shows no velocity
  ranges. The ranges showed for a moment.
- Screen text for blind users: the Pad View, the Track View, Settings and
  the SampQOL questions say their own screen name. The EQ page said
  "Bypass" also when the EQ was on.

Version 0.6.2 (28 December 2026)
--------------------------------

All changes since version 0.6.1.

CHANGED

- Fader Overrides: the Pad View and the Track View each have their own
  line. For example, the FADER nudges in the Pad View and zooms in the
  Track View. After the update, both lines keep your old setting.

FIXED

- Pad View and Track View: Length shows the note length in ticks (1/16 =
  240), as the MPC event list. It showed steps of the zoom, so the same
  note showed another value at each zoom (GitHub #171).
- Load Kit: keygroup programs that give the LFO to the mod wheel (most
  Akai expansions) play with no LFO wobble in pitch, filter or pan, as on
  an MPC with the mod wheel at 0. In 0.6.1 these programs still sounded
  like a phaser.
- Pad View and Track View: Nudge with the FADER or SHIFT + K1 sets the
  offset of the note from the grid, up to half a step, as in stock. A
  second nudge added to the first one, and the value showed only the last
  move. The Nudge value now shows the offset from the grid, also in the
  Track View when you do not turn. While you turn K1, it shows the move in
  grid steps.
- Pad View and Track View: with Parameter Takeover Pickup, K1 (Nudge) and
  K2 (Length) moved the note at the first touch, often many steps. Now they
  wait until the knob passes the value. Scaled and Instant work as set.

KNOWN ISSUES

- A project saved with 0.6 or 0.6.1 keeps the LFO wobble on a keygroup
  track that gives the LFO to the mod wheel. Load the kit again, or set LFO To Pitch, LFO To Filter
  and LFO To Pan to 0.

Version 0.6.1 (28 December 2026)
--------------------------------

All changes since version 0.6.

FIXED

- Load Kit: a keygroup program (for example a piano) plays with its
  natural pitch. Programs that give the LFO pitch to the mod wheel played
  with a fixed vibrato, which sounded like a phaser.
- Pad View and Track View: the pads show your own pad colours (set with
  Rename on the Pad Mixer), as on the SAMPLE screen. Before, all pads
  were blue there.

Version 0.6 (27 December 2026)
------------------------------

All changes since version 0.5.2.

HIGHLIGHTS

- Keygroups: play one sample over the pads in a scale, with chords and a
  piano roll. Load Kit loads keygroup programs, for example an Akai
  expansion bass.
- Layers: one pad plays up to 8 samples, for example 3 snares on one pad.
  The layers play together, by velocity (as velocity layers on the large
  MPC), one after the other or at random.
- Save drumkits: save a drum track as a drumkit, with all its samples and
  the effects of the track and the pads. Load Kit loads it again, on this
  MPC or on another one with SampQOL.
- Multi-Core Audio: drum and keygroup tracks play on 3 CPU cores, not on
  1. A heavy project with many inserts clicks much less.
- Smooth, responsive screen: the display sends only the parts of the
  screen that change, and the play position updates 60 times per second.
  Bars, the play position and knob values move smoothly. With thanks to
  Kerem Kilic (Melodee).
- Vintage MPC sound: record, resample and play with the sound of an old
  12-bit sampler. Each project keeps its sound. With thanks to Lanny C
  (LA-2500, MPC-600-S).
- Mute Quantize: pad mutes, track mutes and UNMUTE ALL wait for the next
  grid line, so a mute starts on the beat.
- MPC 3000 timing + swing: record on the 96 PPQN grid of the MPC 3000 and
  swing as the MPC 3000. With thanks to Lanny C (LA-2500, MPC-600-S).
- Effect presets: load and save presets of plugins and stock effects.
- Expansions in Sample Select: load the kits of your Akai expansions from
  the SD card.
- Type names on the pads, as on a (older) phone.

NEW

- Keygroup tracks: SAMPLE screen, B2 page, SHIFT + B3 (To Keygroup) makes
  a keygroup track from the pad. The pads play the sample in a scale, from
  the KEYS root of the pad: pad D01 plays the sample at its own pitch, each
  next pad one step higher. Pad banks A to C go down the scale, E to H go
  up. A keygroup track opens on bank D; a drum track after it gets its
  bank back. On the B2 page, K1 sets the key, K2 the scale
  and K3 the octave. SHIFT + K1 sets a chord: each pad plays the chord of
  the scale.
- Keygroup tracks: the pads of the key are orange, the other pads white.
  During play, each note lights its pad. Tuner B3 Apply sets the root
  note. Sample Select asks: Replace the sample in the keygroup, or make a
  New Track. CHOP, 16 LEVELS, LOOP, pad mutes, Sample Record, Erase Pad
  and COPY of a pad do not work on a keygroup track (hold MUTE still opens
  Track Mute; ERASE + pad while playing erases the notes of that pad).
  On the SAMPLE screen, SHIFT + B1 / B2 do the same as B1 / B2 (no Loop
  Lock, no Normalize).
- Keygroup tracks: the Pad View is a piano roll, with a piano keyboard at
  the left. In Steps you add, copy, erase and mute notes, and SHIFT + K3
  transposes them. Settings > Piano Roll and Piano Key Names set what it
  shows.
- Keygroup tracks: an Arp. On the Tune page, SHIFT + K2 sets the pattern
  and SHIFT + K3 the octaves. With NOTE REPEAT, the held notes play one at
  a time. The held pads stay lit, and the pad of each note lights up when
  it plays. Each keygroup track keeps its own Arp.
- FADER: on a keygroup track, Pad Volume sets the track volume. You need
  not change the FADER menu when you go from a drum track to a keygroup
  track.
- Keygroup tracks have the Layers page too: up to 8 layers in each zone.
  With more zones, the page edits the zone of the last pad that you push.
- Load Kit of a keygroup program (.xpm or .xtd, for example an Akai
  expansion bass) makes a keygroup track with its keygroups, velocity
  layers, envelopes, filter and LFO. B2 (Notes) gives the new track the
  notes of the current keygroup track, to hear them with another kit.
  A WAV that is already in the project is not copied again.
- Keygroup tracks have their own inserts on the Mixer (Track level). The
  Mixer opens there: a keygroup track has no Pad level. Dup. Track copies
  a keygroup track, with or without its events.
- Save Keygroup: SHIFT + SAMPLE SELECT on a keygroup track saves the
  keygroup as a .xpm program with its samples, in a new folder with the
  name of the keygroup. Load Kit loads it again.
- Bounce: SHIFT + B3 "Bounce" on the SAMPLE screen (or Track View,
  SHIFT + B3 "Dupl/Bounce", then B3) on a keygroup track records its part of
  the current sequence into one sample on a drum pad (a pad you pick, or a
  new drum track). The pad
  plays it at the same level, and the keygroup track is muted in that
  sequence. One UNDO removes it.
- SAMPLE screen, Layers page (B2): put up to 8 samples on one pad. Play
  mode Stack, Velocity, Cycle or Random. Each layer has its own level,
  tune, offset and velocity range. The project stays a normal MPC project:
  a stock MPC Sample plays the layers too.
- Layers page, Sample Select: push your pad to try the file in the full
  pad, with all its layers and effects. Push the ENCODER to keep the file.
  B1 (Back) puts the old sample back.
- Layers page (drum track): copy the layers of a different pad onto your
  pad. Try each pad and hear it before you keep it.
- Settings > Layers Page: Hide hides the Layers page on a drum track (B2
  shows Tune and Play only, as in stock). The layers of a pad still play.
  A keygroup track always has its Layers page. Default Show.
- Load Kit on a .xpm or .xtd file loads the layers of each pad (up to 8)
  with their settings: velocity range, level, pan, tune, start, end,
  reverse and play mode. The pad volume and pan, the Amp Env, the Filt Env
  and the filter (type, cutoff, resonance) of the kit also load. Also
  the mute group, Mono / Poly, Sample Play (One Shot, Note On) and Warp
  (sample tempo, stretch, Seq) of each pad. While the sequencer records,
  Load Kit does not load and asks you to stop the recording first.
- Load Kit on a .xpm or .xtd file also loads the loop of each layer
  (Forward, Ping-pong, Rev Loop and the loop start). Save Drumkit saves it.
- Resample one pad on a pad with layers: keep the layers (one new sample
  for each layer), only layer 1, or all layers in one sample.
- Multi-Core Audio: drum and keygroup tracks play on 3 CPU cores, not on
  1. A heavy project with many inserts clicks much less. Turn it off in
  Settings > Multi-Core Audio (it applies after a restart).
- Settings > Sound: Vintage MPC. All pads play as on an old 12-bit sampler
  (pitch without interpolation). Recordings and resamples get the same
  sound. Each project keeps its Sound. With thanks to LA-2500 (MPC-600-S).
- Vintage MPC sound when you load or resample: Settings > Load Sound
  (Sample Select), Settings > Drumkit / Keygroup Sound (Load Kit) and
  Resample Pad K2 give each new sample a 12-bit / 29.76 kHz sound. Drumkit
  / Keygroup Sound Always Ask (default) asks at each Load Kit.
- Input FX page, K2 and K3: the rate (7 to 44.1 kHz) and bits (4 to 24) of
  a recording. SHIFT + K2 and SHIFT + K3 set normalize and anti-alias.
  44.1 kHz / 24 bit is Clean, as in stock. The take becomes a real sample
  in that format, also with To Seq and Looper. With thanks to LA-2500
  (MPC-600-S).
- Mute Quantize: while the sequence plays, pad mutes, track mutes and
  UNMUTE ALL wait for the next grid line, so a mute starts on the beat. A
  recording puts the mute on the line. Turn it on in Track Mute (B1) or in
  Settings.
- Settings > Timing + Swing: MPC 3000. The sequencer records on the 96
  PPQN grid of the MPC 3000, and Swing (Time Correct, Rec Quantize, Note
  Repeat) swings as the MPC 3000. RT Swing (SEQ, K3) moves in the 13 MPC
  3000 swing steps of the 1/16 grid. With thanks to LA-2500 (MPC-600-S).
- Explode: B2 in the question picks This Seq or All Seqs. All Seqs uses
  the notes of all sequences: each pad gets one track with its notes in
  each sequence, and the old track is muted in each sequence where it has
  notes. During Explode the MPC shows its progress, and after it the
  number of new tracks.
- Step Edit (Pad View and Track View): 16 LEVELS works. Play and record
  with Velocity, Filter, Tune or Scale, also with SEQ RECORD while the
  sequence is stopped. Not on keygroup tracks and not with Steps on.
- Pad View Spread of a chopped pad, Steps off: the pads play the slices,
  as in Chop Mode. Pad 1 plays slice 1, PAD BANK B plays slices 17 to 32.
  Note Repeat and recording play the slice too. With the sequence
  stopped, REC + a pad adds that slice at the cursor, as in the Pad View.
  The pads light as in Chop Mode, and a slice that plays lights up white.
- Pad View and Track View: MUTE on notes of a muted track (for example the
  old track after Explode) shows "Track Muted". Unmute the track in Track
  Mute.
- Hold SEQ and push PAD BANK (or hold PAD BANK, then SEQ): select the
  sequence bank without the SEQ screen, also on the Pad FX, Flex Beat and
  SEQ screens. A tap = the next bank; hold PAD BANK and push pad 1-8 =
  bank A-H. Pads 1-8 show which banks have sequences: yellow = used, dim
  yellow = empty.
- Song: ERASE removes the selected row, SHIFT + ERASE copies it, + and -
  move it up and down (with UNDO). LOOP plays the current row again and
  again while the song plays; the B2 label shows LOOP and the sequence
  (LOOP A03), and the LOOP button lights.
- Song: the pads light only the sequences with events, in the SEQ
  screen colours (magenta = current).
- Settings > Track Mutes Per Seq and Pad Mutes Per Seq: Off uses one set
  of mutes for all sequences, as in stock. The default stays On. Restart
  the MPC after a change.
- Settings > FX Tails on Mute: Ring Out (with Mute Type Audio): a pad or
  track mute stops the sound, but the delay and reverb tails of the insert
  effects ring out. After the unmute you hear a long sample again from that
  point.
- Settings > Full Level Default: FULL LEVEL (SHIFT + PAD 1) is on or off
  when the MPC starts and at New Project.
- FULL LEVEL is kept with the project: Save Project keeps it, and it comes
  back when you open the project or a template. A project saved before
  keeps the FULL LEVEL that is on when you open it.
- Settings: Tap Tempo Round rounds the tapped tempo to a whole or a half
  BPM.
- Save drumkits: a drum track goes into a drum program (.xpm) with a copy
  of its samples and the insert effects of the track and the pads. SHIFT +
  SAMPLE SELECT on a drum track asks: Sample (the stock Save Sample) or
  Drumkit. Load Kit loads the drumkit again with the same pad values and
  effects.
- Expansions in Sample Select: with an SD card, B2 steps through
  Internal, External and Expansions. Expansions opens the folder
  Expansions on the SD card (the MPC makes it when it is not there) and
  shows only kits and folders. Put your unpacked expansions there and
  load a drum or keygroup kit with B3 (Load Kit). Back stops at the
  Expansions folder. When the folder is empty, a message tells you where
  to copy your expansions. B2 (Hide Expansions) on that message, or
  Settings > SAMPLE BROWSER > Expansions on Sample Select B2 Off, hides
  Expansions.
- Quick Save: hold STOP and push PAD 16. The MPC saves the project at once
  in its own file, with no name screen. A project that has no file yet
  opens Save Project first.
- Save Project with Overwrite keeps the previous version of the project.
  If a project does not load (for example after a crash during a save),
  Load Project offers Backup: it loads the previous version.
- SAMPLE SELECT: kits and programs show above the audio files, below the
  folders, in each sort.
- Sample Select: New Folder (B3) also works on the internal storage, in
  User and the folders in it (firmware 1.4.0.8).
- Save Project: the folder page shows the projects of the folder, as
  Load Project does. Push the ENCODER on a project to use its name.
- Name screens (Save Sample, Save Project, Rename): type the name on the
  pads, as on a phone (issue #86). Settings, Name Entry: Pads or Encoder.
  With Pads, the screen shows no title: the name box and the pad keys are
  bigger.
- Save Sample, Save Project, Save Keygroup and Save Drumkit: SHIFT + B3 on the
  folder page makes a new folder. The page then opens in it.
- Export: the file name can show the key of the sequence, for example
  "MyTrack - Dm.wav". The MPC finds the key from the samples that the
  sequence plays and from the sound during play. When it is not sure, it
  asks for the key before the export. You can set the key of each
  sequence by hand; the project keeps it.
- Effect presets: on the effect page of an insert, B2 Preset opens the
  presets of the effect. A plugin has its own presets or preset files
  (.xpl) in its Presets folder. Hold B2 and turn the ENCODER for the
  previous or next preset.
- MPC 3 factory presets for the stock effects: copy the effect folders of
  your own MPC 3 software to the SD card, in Plugin Presets/Factory. B2
  Preset shows them.
- Save your own effect presets: SHIFT + B2 Save on the effect page, for
  plugins, stock effects and Kill EQ. They go to the SD card, in the MPC
  preset format. Rename and Delete them in the preset list.
- MIDI Learn of insert effects: in Learn mode, turn K1-K3 (or SHIFT +
  K1-K3) or push B3 (Bypass) on the effect page of an insert. Then a MIDI
  knob controls that knob, or a MIDI button turns the effect on or off,
  on every screen. It works for pad, track, submix and master inserts.
  UNDO sets a move back, and with REC + PLAY the moves become automation
  (not on the master).
- MIDI Learn > Learn Command: Knob FX K1-K3 and Knob FX SHIFT+K1-K3. A
  MIDI knob controls the Knob FX on every screen, also when KNOB FX is off.
- MIDI Learn of Input FX: Learn Command "Input FX On/Off" turns all input
  effects on or off on every screen, as B2 on the Input FX page. On the
  effect page of an Input FX slot, learn K1-K3, SHIFT + K1-K3 and B3
  (Bypass), as for the other inserts. For example, a MIDI foot switch
  turns the amp, the delay or the reverb on the input on or off while you
  play.
- Settings > Knobs Send MIDI CC: K1-K3 send a MIDI CC, as the FADER does with
  MIDI CC. Use them to control a DAW or a plugin. Off by default. A Shortcut
  (SHIFT + a pad) can switch it On and Off.
- Ch. Mixer, Input strip: K3 sends the input monitor to Direct, a submix
  or the Master. You hear the input through the effects of that bus, for
  example to play a synth through the same master as the beat. The
  recording keeps only the input and its Input FX. The project keeps the
  setting. B3 on the Input strip sets the Monitor (Off, Auto, On) and K2
  the Source (Mic, Rear, USB, Resample, Rear+USB, ...), as on SAMPLE
  RECORD.
- The display sends only the parts of the screen that change, without
  tearing, and the play position (SEQ screen and waveform) updates 60
  times per second. Bars, the play position and knob values move more
  smoothly. With thanks to Kerem Kilic (Melodee).
- SAMPLE Trim page and Chop Mode: the waveform zooms and moves smoothly
  to its new place (about 0.2 s). The line stays on the waveform. Small
  ENCODER steps show at once. With thanks to Kerem Kilic (Melodee).
- SAMPLE screen: a faint grey zero line in the waveform. Zoom in to see
  where the wave crosses zero, for Start and End points without a click.
  Settings > Zero Line turns it off.
- Settings > B1 Page Mix: Hide removes the Mix page from the SAMPLE screen.
  B1 then steps through Trim > Amp Env > Tail (on a keygroup track: Trim >
  Amp Env). The labels and the page dots show only these pages. Volume, Pan
  and Kit Volume of the Mix page are also on the Mixer. When you set Hide
  while the Mix page shows, the screen goes to Trim. Default Show, as in
  stock.
- A log for freezes: when the screen or the sound stops, SampQOL writes
  hang.log in autorun/logs on the card. Send the logs folder with a bug
  report.
- SampQOL starts from the boot menu HS Boot loader of Henry Skillz.
  16 USB Outputs and USB 48 kHz also work when a boot menu starts SampQOL.

CHANGED

- Sample Select loads a sample about 10 times as fast. The
  "Loading" screen does not show. With thanks to Henry Skillz (DSB).
- SampQOL uses about 9 MB less RAM. More RAM stays free for big
  projects.
- Faster start: after a project load, the MPC does not detect the tempo
  again of samples that already have a tempo. A project with long samples
  was busy for about 20 seconds after each load.
- SAMPLE SELECT and Load Project: a folder on the SD card with many
  folders in it opens much faster, also the first time after a start.
  This works with each sort: Name, Date and Type.
  With thanks to Henry Skillz.
- Settings > USB 48 kHz is no longer Beta. Users report clean USB audio
  with it.
- The stock message "Insufficient space on drive" shows which storage is
  full: "Internal storage full" or "SD card full", with what to do.
- Internal storage: the MPC keeps more space free, so stock "Insufficient
  space on drive" shows less often. The project safety net deletes
  unused copies during the session and after each save. After a save with
  little space left, the MPC removes old undo steps. When the internal
  storage is almost full after a save, it offers to reload the saved
  project or tells you to move projects to the SD card. It asks at most
  once for each project, and only in the first minute after the save.
  When the memory (RAM) is too low for a reload, it tells you to restart
  the MPC and load the project.
- Load Kit does not start when less than 400 MB would stay free on the
  internal storage (stock then refuses to save). The message says that the
  project is safe and how to free space. After the next save, the MPC
  offers to reload the project when that gives back enough space.
- The RECOVERY window shows how much space Delete frees.
- Messages and the manual say RAM (working memory) or internal storage, not
  "memory". For example NOT ENOUGH MEMORY is now NOT ENOUGH RAM.
- SEQ screen: hold SEQ and turn the ENCODER to select a sequence, as on
  the SAMPLE screen. The select grid shows the sequence that you get when
  you release SEQ. The ENCODER alone moves the play position, as in stock.
- Pad View Steps: a page always starts on a bar line, also with triplet
  grids and in 3/4 or 7/8. Steps past the bar are dark.
- Pad View Steps: the pad of the cursor step pulses, so you see the
  cursor on the pads.
- 16 Levels Scale grid: with a Chord, each cell shows the tones of the
  chord ("F A C D"), not a chord name. "F6" looked like the note F in
  octave 6.
- 16 LEVELS Tune and Scale: with a Poly pad in Note On mode, the held
  pads play together, and each recorded note is as long as you held its
  pad. A Mono pad stops the pad before it, as before.
- SAMPLE Trim page and Chop Mode, zoomed in: Start, End and Loop show
  their value as a % of the whole sample, as when not zoomed in.
- Sample Select: SHIFT + a pad makes any pad the load destination, also a
  pad with a sample (issue #123). The SHIFT + pad functions do not work in
  Sample Select.
- Multi Select on the SAMPLE screen: SHIFT + CHOP (Note On) and
  SHIFT + LOOP (Reverse) now set all selected pads, not only the current
  pad. One UNDO puts all pads back.
- SHIFT + B3 on the Knob FX bar of the SAMPLE screen does
  nothing (stock Flatten Pad). Use Resample one pad (SHIFT + PAD 11).
- COPY of a pad to another track: each destination pad gets its own copy
  of the sample, as a copy on the same track. A chop or Normalize on the
  copy no longer changes the source pad. When all 128 pads of the source
  track have a sample, the pads share the sample and the display shows,
  for example, "Track 01 is full".
- A sample with an uncommon rate below 44.1 kHz (for example 29.76 kHz,
  as from an old sampler) plays without interpolation, as on the old
  sampler, also with Settings > Sound: Clean. The common rates 8, 11.025,
  16, 22.05, 24 and 32 kHz play as in stock.
- Stems Separation: K1 (Qual) shows two boxes, Fast at the left and High
  at the right, as SEQ RECORD K2 (Free / Seq).
- Load Sample and Load Kit questions: New Track is now always B3. Replace
  (or Load on an empty track) is B2. After New Track, the MPC shows the
  number of the new track, for example "Track T03".
  Extract: New Track is now B3 too. Do It! or Replace is now B2.
- A new track (New Track, Dup. Track, Explode) gets the free colour with the
  most contrast to the tracks next to it in the track grid: left, right,
  above and below. Two tracks side by side no longer get two greens. The
  three darkest colours (Midnight, Indigo, Violet) come only when the other
  colours are in use. Your existing track colours do not change.
- Rename: the Track and Pad preset lists have "Guitar".
- Export page: push the ENCODER on Sequence, Key, Start, End or Tail, turn
  the ENCODER to change the value, and push again to confirm. Before, each
  push gave only the next value.
- Monitor Auto: you also hear the input on the Ch. Mixer while the Input
  strip is selected, so you hear what you set there.
- Settings: new groups PAD + TRACK VIEW, MUTE and MIDI, so SEQUENCE,
  SAMPLE and SYSTEM are shorter. Your saved settings and open groups stay.

REMOVED

- Settings > USB Click Repair. USB 48 kHz removes the cause of the
  clicks, so the repair is not needed.

FIXED

- UNDO of Dup. Track To Submix works without a crash. Before, the MPC
  sometimes restarted at that UNDO (about 1 time in 10).
- Chop Mode: the Tail of a chop (B1 Tail page) stays after you save and
  load the project. Before, a Tail change alone was lost; it stayed only
  when you also changed the chop type or a Start / End.
- A big project stays savable when the RAM is low: the MPC uses less
  RAM for disk streaming, and a save that does not fit shows NOT ENOUGH RAM
  and saves nothing. Before, a save of a big project (for example 16 tracks)
  could freeze the MPC.
- Export: the WAV files have no short gaps in the sound. Before, an export
  of samples that the MPC had not read since the start could miss parts
  of 15-45 ms.
- The project safety net frees the space of samples loaded as .WAV (upper
  case). It kept them on the internal storage until the next start.
- Load Kit: a kit with WAV files that end in ".WAV" keeps its samples
  after a restart. In 0.5.2, the MPC could show "Sample not found" for
  them at the next start.
- Resample one pad while the sequence plays: the pad sounds as before
  while stock asks to stop playback. In 0.5.1, the pad already sounded
  different (for example as One Shot) during the question.
- Looper: while you record, you hear the earlier passes at the same level
  as the pad plays the loop after the stop. Before, the track volume (Kit
  Volume) did not apply to them: in a new project they were 3 dB lower.
- The input monitor on the USB audio plays at the same
  level as in stock. Before, it was 2.4 dB louder.
- Sleep: the first touch after Sleep turns the screen on again, also after
  a long sleep, and also when SampQOL started again while the MPC slept.
  Before, the pad lights could come back while the screen stayed dark.
  The file sleep.log in autorun/logs on the card shows each sleep and
  wake: send it with a bug report.
- Load Kit: each pad gets the Offset of the kit (a later start in the
  sample, or a delay). Before, the Offset was lost.
- Load Kit shows one loading screen for the whole kit. Before, the screen
  and the SAMPLE, SEQ and FADER lights flickered once for each sample.
- Load Kit of a .xpm with a layer Start / End: UNDO and REDO work. Before,
  the MPC could stop (crash) at the UNDO or the REDO of that Load Kit.
- Save to a folder: the folder page does not show the [ProjectData] folder
  of a project. Before, you could save a project in it, and Load Project
  could not find that project.
- Sample Select stays in your folder after New Folder (Cancel or Do It!)
  and after Save Sample or Save Drumkit. Before, it went back to the Home
  Folder (or to the Start Drive), so you did not see your new folder.
- Sample Select: a switch to the SD card shows New Folder on B3 at once.
  Before, the Preview box flashed there for a moment.
- Sample Select, SHIFT held on a folder: the K3 place is
  black. Before, the end of the folder path showed right of Own Sample.
- Chop Mode: ERASE + pad removes that slice, as on stock. Before, the
  ERASE PAD window opened and erased the sample and events of the pad with
  the same number.
- Resample Pad: REDO puts back the settings that the new pad keeps from
  the source pad (for example the KEYS root). Before, REDO
  lost them.
- To Seq: when the MPC shows "Sample Record failed" (for example, the
  internal storage is full), the pad keeps its notes, its sample keeps its
  tempo, and the next Undo undoes your last change. Before, SampQOL added
  the note of the failed take in place of the old notes of the pad, set
  the old sample to the sequence tempo and made an extra undo step.
- Stems Separation with SampleBoot or HS Boot works after the SD card comes
  back under another name (for example "MPC Sample1"). Before, it showed
  "Split files missing", although the files were on the card.
- Stems Separation: when a split file is missing, the screen shows the file
  name and the folder of the split files on the card. This folder is
  different with SampleBoot and HS Boot. Before, the screen showed only
  "Split files missing" and the folder "autorun/split", also with a boot menu.
- Step Edit: SEQ + pad selects a sequence of the sequence bank, as on the
  SAMPLE screen. SEQ + ENCODER into another bank makes that bank the
  sequence bank. MIDI Learn Next Seq / Prev Seq into another bank does
  the same. Before, the SEQ screen could show a sequence of one bank and
  the PAD BANK light another bank.
- SEQ tapped on the Sample, Pad FX or Flex Beat screen, then a pad at
  once: that pad now selects its sequence. Before, a quick pad changed
  the SEQ pad bank instead, so no sequence was queued and the MPC stayed
  on the same sequence.
- Hold SEQ (Sample, Pad FX, Flex Beat screen): the pads show the bank
  that you last used on the SEQ screen. Before, they showed the pad bank
  of the SAMPLE screen, so you could only select bank A sequences.
- SHIFT + PAD BANK + pad: fast track picks one after the other
  always end on the last pad that you push. Before, the MPC sometimes
  stayed on (or went back to) the previous track.
- PAD BANK + ENCODER and SEQ + ENCODER stop at the first and the last
  track or sequence. One turn back selects the next one at once. Before,
  the turns past the end counted, and you had to turn them all back first.
  The grid shows the selected track or sequence at once after each turn.
- COPY to another track: the pads show which pads of the destination
  track have a sample. Before, they showed the pads of the current track.
- Source Rear+USB: a Monitor change (B1 on SAMPLE RECORD, or Input Config)
  turned the USB part off, while the screen still showed Rear+USB. You
  then heard only the rear input.
- NOTE REPEAT on the SAMPLE screen: the knobs keep the SampQOL functions of
  the page. On a keygroup track, the Tune page shows Key, Scale and Octave,
  and the Play page shows Trigger and Fine. Before, the stock drum knobs
  showed (for example Semi Tune), and K1 changed the tune of the keygroup.
  On a drum track, SHIFT + K1 / K2 (Tune page) and SHIFT + K3 Stereo (Play
  page) also work.
- KNOB FX on the SAMPLE screen: the note grid of a keygroup track (Tune page)
  and of 16 LEVELS Scale stays, with the Knob FX knobs under it. Before, the
  grid went away while Knob FX was on.
- Hold KNOB FX and turn the ENCODER: at the first or last effect, more turns
  do nothing, and one turn back selects the next effect. Before, the extra
  turns counted, and you had to turn them all back first.
- Show Knob Values Always: knobs with a dB value (for example Volume and
  the Sample Record Threshold) show their label and value. Before, they
  showed only the label, and only the value while you turned them.
- Settings > MIDI Learn > Learn Controls: the screen shows no Back label
  for B1 while Learn mode is on. Before, it showed Back, but B1 was a
  control to learn. SHIFT + B1 ends Learn mode.
- VST2 plugins: a spare copy of a plugin in another folder gives no
  "PLUGINS NOT FOUND" message when the plugin is also in VST2 Plugins.
  Before, the message counted the copies, while the plugins worked.

FIXED (STOCK PROBLEMS)

- Song > Export > Sequence: RT Swing (SEQ K3) and Step Edit change the
  sequence on the screen. Before, they changed the new "From Song"
  sequence until you selected another sequence, so a WAV export of the
  sequence on the screen had no swing. The same after Undo of the export.
- No more click when the sequence loops back to the start. Stock Flex Beat
  (on the master) muted all sound for a moment at each loop restart, so a
  note on the first step could click, often every other loop. This is fixed
  when the loop is a whole number of 4/4 bars.
- SAMPLE SELECT: a sample from a file that ends in ".WAV" stays in the
  project after a restart. Before, the MPC showed "Sample not found" for
  it at the next start.
- SD Card Access works while a VST2 plugin from the SD card
  is loaded. Before, the plugin held the card: SampQOL showed "SD card is
  busy", and stock gave the card to the computer while the MPC still used
  it.
- ENCODER: when you turn it fast and then turn it back, the value goes
  back one step at a time. On the SAMPLE Trim page, a fast turn moves
  Start and End only in the turn direction. Before, a turn back jumped up
  to 8 steps, and Start and End could jump back and forth.
- K1-K3: a slow turn goes only in the direction that you turn. Before,
  the value sometimes stepped back for a moment.
- SAMPLE Trim page (K1-K3) and Chop Mode (K1, K2), zoomed in: after a
  knob turn, the first ENCODER step moves the waveform smoothly to the
  line in the centre. Before, the waveform jumped there in one step.
- SAMPLE Trim page (K1-K3) and Chop Mode (K1, K2), zoomed in: each knob
  step moves the line. Before, 1 step in 4 did not move it, so the line
  moved in jerks.
- SAMPLE SELECT and Load Project: the selection stays where you scroll
  while a big folder loads. Before, it jumped back to the top each time
  the list got more rows.
- 16 LEVELS: a pad that you hold while you turn 16 LEVELS off stops when
  you release it. Before, its sound played on, its MIDI note stayed on,
  and a recording of it got no note.
- COPY: after COPY, all pads show their normal colour. Before, a pad that
  you pushed two times during COPY kept the COPY colour.
- Name screens with Name Entry set to Encoder: a name that starts with a
  capital letter keeps it. Stock showed and saved the first letter in lower
  case, for example "boomBap" for the sample "BoomBap".

KNOWN ISSUES

- The EQ knobs do not record automation.
- Settings > Sound: Vintage MPC works only with SampQOL. A pitched pad sounds
  smoother on stock and on another MPC. A Vintage MPC take or resample (29.76 kHz)
  sounds smoother there at every pitch.
- Ch. Mixer, Input strip: a turn of K3 (input route) can give a short
  click on the input monitor, as a route change in stock. The recording
  has no click.

NOT ON FIRMWARE 1.3.0.12

- These functions work only on firmware 1.4.0.8. On 1.3.0.12 the MPC works
  as stock there.
- Vintage Emulator Mix: the Mix knob (K2) works only for the type SP1200
  Ring, on the effect page of the insert. The types MPC3000, MPC60 and
  SP1200 play 100 % wet, as in stock, and Knob FX K2 is not Mix.
- SAMPLE Trim page and Chop Mode: the waveform zooms and moves at once,
  not smoothly. Zoomed in, Start, End and Loop show the value of the
  zoomed view, as in stock, not the % of the whole sample. The ENCODER
  fix (one step back after a turn the other way) works on both.
- New Folder in Sample Select on Internal: on 1.3.0.12 the internal
  storage of Sample Select holds only the factory content, which is
  read-only. New Folder on the SD card works on both.
- VST2 plugins: stock firmware 1.3.0.12 cannot load VST2 plugins. Effect
  presets of the stock effects and Kill EQ do work.

Version 0.5.2 (7 December 2026)
-------------------------------

All changes since version 0.5.1.

NEW

- Settings > USB 48 kHz (Beta): the USB audio runs at 48 kHz. Phones
  that work at 48 kHz (for example the Google Pixel 8a) then send USB
  audio with no clicks. The USB input gets 1 ms more latency. Firmware
  1.4.0.8 only.
- Chop Mode: when the sequence plays a slice, its pad lights up white, as
  the normal pads do. In stock, the slice pads do not light up.
- SampQOL writes each click or dropout (a short audio overload) to the
  file spikes.log in autorun/logs on the SD card. Send this file with a
  report of clicks.
- Pad View, Steps on: step 1 can be on the top left pad (pad 13), so you
  read the steps as a page. Set this in Settings > Step Edit Step 1. The
  default stays Bottom Left (Pad 1).
- MIDI Learn: new commands for the mixer. A MIDI fader or knob can set
  Track Volume and Pan 1-16, Submix Volume and Pan 1-8, or Master
  Volume, also for a track that is not selected. A MIDI button can solo
  Track 1-16 or Submix 1-8. One UNDO sets back one move, also of more
  faders together. While you record, the moves become automation.
- Firmware 1.4: the Song rows show the sequence name ("A01 Intro"), as
  on firmware 1.3.0.

CHANGED

- Auto Save waits for a pause. Stock saves the project every 10 seconds
  while you work, and then the screen and the pads stop for a short time
  (longer with many tracks). SampQOL saves when you did nothing for 3
  seconds. When you play without a pause, it saves at least once a minute.
- Pad View and Track View: a note belongs to its nearest step. Up to
  half a step early or late, it stays on that step. The length of the
  note no longer counts. Now the lit pads (Steps), the cursor, a
  selection, Copy and ERASE always agree. A lit pad always plays its
  note, also after live recording. The screen still shows each note at
  its real time.
- Pad View: at the last pad of a bank, SHIFT + ENCODER goes on to pad 1
  of the next bank (A16 to B01, H16 to A01), as in MPC OS 3.9.1. To go
  back to pad 1 of the same bank, as before, set Settings > Pad View
  Scroll to Current Bank.
- Pad View Spread (the notes of a chopped pad on rows by slice or Tune):
  the Tune rows show the highest value at the top, as on the pads.
- Explode works only with the sequence stopped. While the sequence
  plays, the MPC shows "Press STOP first".

FIXED

- Export with stems: the export no longer stops at 0 % (issue #129). In
  0.5.1, a file after the first could stay at 0 %, and then the power
  key did not work. Now the MPC waits a short time (about 0.3 s) between
  two files.
- Firmware 1.4: a track mute while you record (REC + PLAY) no longer
  restarts the MPC. In 0.5.0 and 0.5.1, a mute or unmute in Track Mute
  mode or in the Ch. Mixer with Mute Type Audio made the MPC restart.
- Firmware 1.4: Song mode no longer restarts the MPC when the song rows
  change. In 0.5.0 and 0.5.1, this happened sometimes, mostly after
  Insert, B2 (Remove), UNDO or REDO.
- Explode of a track with many pad effects uses much less memory (about
  1/4). Explode does not start when the new tracks would fill the
  memory. In 0.5.1, Explode could fill the memory: on firmware 1.3.0
  the MPC restarted, on firmware 1.4 Explode stopped ("Not enough
  memory") and UNDO after it restarted the MPC.
- Firmware 1.3.0: Delete Track and Explode work after every start. In
  0.5.1, the MPC could restart (rarely) when they deleted a track.
- Firmware 1.4: the first FX Select or Insert FX list after a start opens
  at once. In 0.5.1, the screen could stop for up to a minute while
  SampQOL looked for plugins in the wrong folder.
- 16 Levels Scale: when the Chord stops (Chord Off, Scale off or 16 LEVELS
  off), a pad that the Chord set to Poly goes back to Mono. A pad that you
  set to Poly yourself stays Poly. In 0.5.1, the pad stayed in Poly: notes
  rang on, used more voices and more CPU.
  If you recorded a chord while the Chord was on, the pad stays Poly, so
  the recorded chords play in full also with 16 LEVELS off.
- MIDI out: STOP ends every 16 Levels note that a Glob. track sent. In
  0.5.1, such a note could stay on in the external synth after STOP.
- MIDI out: two tracks on the same MIDI channel can play the same note.
  Each note-on now gives a new attack, and the note always ends. In
  0.5.1, one note could stay on in the external synth.
- Pad View and Track View: a note that starts on an earlier page and
  continues into the page shows from the left edge, with a notch. In 0.5.1,
  at a fine zoom, such a note could show on no page.
- COPY to another track: the display now shows the copy for the same
  pad as the source pad, for example "Copy from A01 to Track 02 A01".
  In 0.5.1, the display did not change for that pad, but the copy was
  made.

FIXED (STOCK PROBLEMS)

- Firmware 1.4: Load Project keeps the sequence names that you gave
  ("Intro", "Verse"). Stock 1.4 renames every used sequence to
  "Seq A01" etc. at a load. A sequence with a default name gets the
  stock name, as before.

KNOWN ISSUES

- The EQ knobs do not record automation.
- Firmware 1.3.0: the Vintage Emulator Mix (K2) is only for the type
  SP1200 Ring, on the effect page of the insert, not in Knob FX. The other
  types play 100 % wet, as in stock.

KNOWN ISSUES

- Load Kit: a kit from a large MPC can use a filter type that the MPC
  Sample does not have (for example Low 6 or Vocal1). The pad plays this
  filter, but the Filter page shows "Off". K3 (Type) changes it to a
  normal type.

Version 0.5.1 (4 December 2026)
-------------------------------

All changes since version 0.5.0.

NEW

- Firmware 1.4: a message tells you when a VST2 plugin is in the wrong
  folder on the SD card (for example one folder too deep). The MPC does
  not load such a plugin, and stock shows no message.

FIXED

- Firmware 1.3.0: a change of the MIDI Port in MIDI Config applies to all
  tracks at once, as on firmware 1.4. Before, only the current track
  changed.
- Firmware 1.4: when the VST2 plugin of the Knob FX is gone (SD card out,
  plugin removed), the Knob FX is LP Filter, as in stock. It changed to the
  next plugin in the list.

FIXED (STOCK PROBLEMS)

- 16 LEVELS Tune and Scale on Mono pads: when a recorded note overlaps the
  next note of the same pad, the next note now plays to its own end. The
  next note still cuts the first note (Mono). Stock stopped the next note at
  the end of the first note.

KNOWN ISSUES

- Firmware 1.4: the MPC can restart when you mute or unmute a track
  while you record (REC + PLAY), in Track Mute mode (hold MUTE) or with B3
  (Mute) in the Ch. Mixer. Until the fix: set Settings > Mute Type to
  Event, or set the mutes before you record. Fixed in the next version.
- Firmware 1.4: after a start, the first FX Select or Insert FX list can
  stop the screen for up to a minute. SampQOL reads the folders of the SD
  card to find plugins in the wrong folder. Wait: the screen continues and
  the list opens. Fixed in the next version.
- Firmware 1.4: in Song mode, the MPC can restart when the song rows
  change, mostly after Insert, B2 (Remove), UNDO or REDO. Until the fix: do
  not use UNDO, REDO and B2 (Remove) on the Song screen. Fixed in the next
  version.
- Firmware 1.4: a sequence name ("Intro", "Verse") is lost when you load
  the project: stock 1.4 changes it to "Seq A01" etc. The name is in the
  saved project. Fixed in the next version.
- Pad View, Steps on: a note a few ticks before a grid line (for example
  after live recording) lights the pad of the step before it, mostly after
  a FADER zoom. The screen shows the note on the right step. Fixed in the
  next version.
- The EQ page does not record automation: the MPC records no EQ knob
  moves.
- Firmware 1.3.0: the Vintage Emulator Mix (K2) is only for the type
  SP1200 Ring, on the effect page of the insert, not in Knob FX. The other
  types play 100 % wet, as in stock.

Version 0.5.0 (3 December 2026)
-------------------------------

All changes since version 0.4.2.

HIGHLIGHTS

- One SD card runs SampQOL on the MPC Sample firmware 1.3.0.12 and
  1.4.0.8. The mod finds the firmware by itself.
- Firmware 1.4 (1.4.0.8): at each start, the MPC asks if it
  can start SampQOL. Push Yes for SampQOL, or No for stock. You do
  not have to take the card out to start stock. On firmware 1.3.0,
  SampQOL starts by itself, as before.
- Firmware 1.4: VST2 effect plugins (for example the free HS Effects of
  Henry Skillz) work as Knob FX and as insert effects.
- MIDI Learn: an external MIDI controller controls the buttons, pads,
  knobs and the FADER of the MPC.
- Pad View Spread: CHOP shows the notes of a pad on rows by slice or Tune.
- COPY of a pad can also copy its notes and automation, in all sequences.

NEW

- Pad View: CHOP shows the notes of the selected pad on rows by slice or
  Tune value (Spread). The Pad View edits (Steps taps, selection, Copy,
  Paste, Duplicate, Cut, K1-K3, Humanize, MUTE, ERASE) work on each
  value row.
- MIDI Learn: a knob, fader, button or key of an external MIDI controller
  controls an MPC button, pad, K1-K3 or the FADER. The MPC keeps the
  mappings after a restart. Settings > MIDI Learn shows the mappings:
  delete them or set a button to Hold or Tap.
  A MIDI control can also run a command: Play/Stop, Next Seq, Prev Seq or
  Mute Track 1-16.
- COPY (SHIFT + ERASE) can also copy the notes and pad automation of the
  pad, in all sequences, also to another track. While you hold COPY, turn
  K3 (Events) to Yes. Swap with Events Yes also swaps the notes. The
  start value of Events is in Settings (Copy Pad Events): No, Yes or Last
  Used.
- The AIR Compressor and Bus Compressor effect pages show the gain
  reduction, as the Mother Ducker does.
- Default Attack: set the Amp Env Attack (0 to 127) of each new sample on
  a pad in Settings, for example 0 for drum hits. Default Stock.
- 16 LEVELS: when the sequence plays, the pads light up white, as the
  normal pads do. Stock keeps the 16 Levels pads dark.
- PAD BANK held: the pads show which banks have samples. A bank with
  samples is red, an empty bank is dim red. The current bank stays white.
  In Chop Mode the same for slices, on the SEQ screen for sequences.
- Sort the list of SAMPLE SELECT and Load Project by name, date (newest
  first) or file type, with SHIFT + B1. Folders are always at the top.
  Each screen keeps its own sort.
- When the memory (RAM) gets full, the MPC removes the oldest undo steps
  one by one. You keep your last steps. Stock removes all steps at once.
  When the internal storage gets full, the MPC removes the oldest half of
  the undo steps.
- Pad Double Hit Guard: for a pad that sometimes plays two times. A second
  press of the same pad inside 15, 30 or 45 ms plays nothing. Set it in
  Settings. Default Off.
- Settings > Hold Mute for Track Mute = Off: MUTE stays in pad Mute mode
  when you hold it. PAD BANK + MUTE still opens Track Mute (GitHub #107).
- Metronome sound: SHIFT + TAP TEMPO shows a popup with the metronome
  mode. Turn K1 to select the click sound (8 stock sounds, for example
  Clap or Cowbell) and K3 to set the volume. Stock has no sound
  selection on the MPC Sample.

FIRMWARE 1.4 (1.4.0.8)

- Install: copy the file autorun.sh and the folder autorun to the card,
  as on firmware 1.3.0. Then turn on Developer Mode one time (SHIFT +
  PAD 8, B2 Settings, DEV ENHANCEMENTS (BETA)). See the MANUAL, Install.
  Warning: Developer Mode lets a computer on the USB cable change all
  files on the MPC, without a password. Connect the MPC only to a
  computer that you trust. See the MANUAL, "Is it safe?".
- To start stock with the card in, push No at the start question, or
  rename the file autorun.sh (this also works on firmware 1.3.0).
- After Yes, the display shows the SAMPQOL logo until SampQOL is
  ready.
- VST2 effect plugins (stock Custom Plug-In Support) show in FX Select,
  in the KNOB FX hold list and in the Insert FX list (group Plugins). You
  can also use a plugin as an insert effect on a pad, track, submix or
  the master. The knobs show the names of the plugin settings. The lists
  show 64 effects at most.
- MIDI Config: a change of the MIDI Port applies to all tracks at once.
- SampQOL keeps these functions as on firmware 1.3.0, where stock 1.4
  is different:
  - 16 LEVELS Tune always plays chromatic, as on 1.3.0. The stock 16
    Level scale of firmware 1.4 does not work with SampQOL: use 16
    LEVELS Scale.
  - Sample Record with K2 Seq and To Seq off adds no note to the
    sequence. Stock firmware 1.4 adds a note at the sequence start.
- Sample Select: set the preview volume with the stock SHIFT + K3
  (Preview Vol). K3 without SHIFT does nothing there. On firmware 1.3.0
  (no stock Preview Vol), K3 sets the preview volume, as before.

CHANGED

- SHIFT + PAD 6 opens MIDI Learn. To get the stock Half Speed back, set
  Shift+Pad 6 to Stock in Settings (Shortcuts).
- Pad View and Track View: the zoom is on the FADER only. FADER menu,
  Overrides page: the line Fader Zoom is now Zoom Direction. Horizontal
  (was Bars): the FADER zooms the bars (Pad View Steps: the Grid) and
  SHIFT + FADER the rows. Vertical (was Rows): the other way round. A new
  user gets Horizontal. Your own setting does not change. Up zooms in,
  for the bars and for the rows.
- Pad View and Track View: SHIFT + K3 transposes the selected notes (the
  16 Levels Tune of each note; in Spread: one row up or down).
- SampQOL keeps your last project in its own folder. This is so that
  stock on firmware 1.4 does not show "Unsupported number of Tracks" at
  start-up. Stock without SampQOL (no card, or No on firmware 1.4)
  opens an empty project; your project comes back at the next start of
  SampQOL. Before you stop using SampQOL, save your project.
- Less CPU: Submix 2 to 8 use no CPU until you use them (route a pad or
  track to them, or change one of their settings). When a sequence plays,
  this saves about 2.5 % of one CPU core. The sound does not change.
- CPU/RAM Monitor, Warn Only: the bar shows an audio dropout (XRUN) only
  when you can hear it, for 3 seconds. The bar for a high audio load or
  RAM use goes away after 5 calm seconds (was 10). On firmware 1.4 the bar
  does not show for RAM use: the stock "Low Memory" message warns for
  that.
- Insert FX list: when you load an effect, UNDO and REDO show the effect
  name and the slot (for example "Color Comp." and "Slot 1 T01"), not
  "Assign Insert".
- Firmware 1.4: Vintage Emulator has a Mix knob (K2) for all types:
  MPC3000, MPC60, SP1200 and SP1200 Ring. Turn it down to blend the dry
  sound back in. It works in Knob FX and as an insert, and the project
  saves it. Firmware 1.3.0: only SP1200 Ring has the Mix knob, on the
  effect page of the insert (see KNOWN ISSUES).
- The key of a pad follows its Tune. The Tune page (SHIFT + K2) and the
  Tuner Key page show the key that the pad plays: the key of the sample
  plus the Semi and Fine Tune of the pad. Example: a sample in A min with
  Semi +3 shows C min. The sample keeps its own key in the project and the
  WAV file.
- MIDI out: a track with the MIDI channel Glob. (the default) sends the
  16 LEVELS Scale and Tune notes that you hear, with all chord tones and
  the Arp.
- Stems Separation: each stem pad starts as a copy of the source pad, with
  its Tune, Warp, envelope, filter, pan and the other pad settings. Mute
  Grp is Off, so the stems do not cut each other. When the source pad has
  insert FX, you choose: No FX or Copy FX (each stem pad gets the FX).
- Export: when a file cannot be saved, the error tells you if the SD card
  has a fault ("Try another SD card") or was removed. The MPC shows this
  only when it is sure that the card is the cause.

FIXED

- Pad View: Paste on another track works at the same step and pad
  row as the copy. Before, when that track had notes there, Paste did
  nothing.
- Export: the mixdown and the stems have sound after you used the Song
  screen. In 0.4.2, the first export after a visit to a Song screen with
  steps gave a file of silence.
- Pad View and Track View: K1 (Nudge) moves a note on the first step of a
  page back, also after a paste. The view follows the note. Before, such a
  note moved only forward.
- Pad View and Track View, while the sequence plays with Follow Playhead:
  when the view shows another page than the cursor, the first knob turn
  now shows the page of the cursor and edits nothing. Before, the knobs
  changed a note that you could not see, and K2 / K3 started from the
  wrong length and velocity.
- Pad View: when you zoom in on the bars, the cursor stays on its place.
  Before, a cursor in the second half of the sequence could jump back to
  the end of the first half.
- New track (PAD BANK + turn): the audio no longer stops for a short
  time. Before, each new track repainted all pad lights 128 times, and
  the CPU/RAM Monitor could show the orange XRUN bar.
- Pad Color (Do It! on a pad) and the stock All Pads Color: the audio no
  longer stops for a short time, also not at Undo. Before, the pad
  lights were repainted up to 130 times in one go.
- Dup. Track with events: a note that you add in Step Edit on the copy
  stays. In 0.4.2, notes added right after the Dup. Track (or after its
  Redo) were lost until you selected another track and back.
- Dup. Track with events: REDO brings back the note edits on the copy.
  After UNDO past the Dup. Track and REDO, the copy lost all later note
  edits (velocity, tune, Time Correct); the source track kept them.
- Resample Pad: SHIFT always shows Pad FX (B2) and Knob FX (B3), also
  when the effect is off. In 0.4.2, SHIFT showed them only with the
  effect on.
- 16 USB Outputs On: the input monitor (AUDIO IN) plays on USB 1-2.
  Before, you heard the input only on the main outputs, not over USB.
- Sample Select: a kit with an MP3, FLAC, AIFF or OGG preview file in
  [Previews] plays it. Before, only a WAV preview played.
- Auto Key: Redo of a new sample (Sample Select, Sample Record, Resample)
  brings its key back. Before, the sample came back with key Off.
- A MIDI keyboard plays the current track after a project loads. A project
  saved without an armed track stayed silent for external notes until you
  selected another track.
- ERASE + pad asks first for a pad with notes or automation, also after an
  update from a version before 0.4.0. The old setting Off erased the pad
  at once. The update sets Pads With Events one time.
- Stems Separation: each stem gets the tempo of the source sample. Each
  stem had its own guessed tempo, so with Warp the stems played at
  different speeds.
- The FADER MIDI CC Number and MIDI CC Channel stay as you set them after
  a restart. In 0.4.0 to 0.4.2 they went back to CC 7 and channel 1 at
  each start.
- SAMPLE RECORD: after ERASE + pad on the SAMPLE RECORD screen, the pad
  records again. In 0.4.0 to 0.4.2 that pad did not record until you
  restarted the MPC.
- View Follow Playhead: the Pad View and the Track View go to the next
  page at the moment the playhead gets there. Before, the old page stayed
  on the screen for a short time without the playhead line.
- A rare crash when you turn off the MPC is gone.

FIXED (STOCK PROBLEMS)

- A rare crash at a project load, SEQ COPY or Undo of Clear Seq is gone.
  Stock read the time signature of the sequence on the audio thread while
  the MPC changed it.
- 16 LEVELS Tune and Scale with Note On: when you release a pad, the note
  of the next pad that you hold keeps its length in a recording, as you
  hear it, also with a Chord and fast pad changes. Stock ended that note
  too, so it recorded much shorter than you played it.
- SEQ COPY: after Undo and Redo of a copy, the copy keeps the edits that
  you made on it later. After Undo of a copy, Undo also works again for the
  edits that you made on the target before the copy. Stock lost these edits
  on Redo, and their Undo did nothing.
- Clear Seq and Song "Convert to Sequence": the same fix as for SEQ COPY.
  After Undo and Redo, the sequence keeps the edits and recordings that you
  made on it later. After Undo of a Clear Seq, Undo also works again for
  the edits that you made before the clear.

KNOWN ISSUES

- Firmware 1.4: the MPC can restart when you mute or unmute a track
  while you record (REC + PLAY), in Track Mute mode (hold MUTE) or with B3
  (Mute) in the Ch. Mixer. Until the fix: set Settings > Mute Type to
  Event, or set the mutes before you record. Fixed in the next version.
- Firmware 1.4: in Song mode, the MPC can restart when the song rows
  change, mostly after Insert, B2 (Remove), UNDO or REDO. Until the fix: do
  not use UNDO, REDO and B2 (Remove) on the Song screen. Fixed in the next
  version.
- Firmware 1.4: a sequence name ("Intro", "Verse") is lost when you load
  the project: stock 1.4 changes it to "Seq A01" etc. The name is in the
  saved project. Fixed in the next version.
- Pad View, Steps on: a note a few ticks before a grid line (for example
  after live recording) lights the pad of the step before it, mostly after
  a FADER zoom. The screen shows the note on the right step. Fixed in the
  next version.
- The EQ page does not record automation: the MPC records no EQ knob
  moves.
- Firmware 1.3.0: when you change the MIDI Port in MIDI Config, only the
  current track changes. Select each other track one time to send it on
  the new port.
- Firmware 1.3.0: the Vintage Emulator Mix (K2) is only for the type
  SP1200 Ring, on the effect page of the insert, not in Knob FX. The other
  types play 100 % wet, as in stock.

Version 0.4.2 (23 November 2026)
--------------------------------

All changes since version 0.4.1.

FIXED

- Notes that you copy to another track play with the same timing. RT Swing
  (SEQ, K3) is one value for the whole sequence, for all drum tracks. Each
  track had its own RT Swing, so the copy played with a different swing
  (GitHub #95).

- 16 LEVELS in Scale, on a track with its own MIDI channel: the pad
  pressure (aftertouch) goes out on the note that plays. It went out on
  the pad's own note, a note that did not play. A synth could then keep a
  note playing after you let go of the pad.

- Load Kit loads a drum program (.xpm) that MPC 3.9 or newer saved. It
  showed "Only a drum program can load as a kit", also for a drum program.
  MPC 3.9 saves a .xpm in a new file format, with its WAV files in a folder
  next to it: for Boom Kit.xpm, the folder Boom Kit_[ProgramData]. As
  before, only the samples load.

KNOWN ISSUES

- SAMPLE RECORD: after ERASE + pad on the SAMPLE RECORD screen, that pad
  does not record again until you restart the MPC. Other pads still
  record. To prevent this, erase the pad on the SAMPLE screen. The next
  version fixes this.
- The FADER MIDI CC Number and MIDI CC Channel go back to CC 7 and
  channel 1 when you restart the MPC. This also occurs when you set them
  in mpcqol.conf. Set them again after each start.
- Resample Pad: SHIFT shows Pad FX (B2) and Knob FX (B3) only when that
  effect is on. With no effect on, SHIFT shows nothing. Turn the effect
  on first (a Pad FX in Fixed or Latch, or the Knob FX). The next version
  always shows both.
- MIDI Config: when you change the MIDI Port, only the track that you
  see changes to the new port. The other tracks still send to the old
  port until you select them. After a port change, select each track
  once. The next version changes the port of all tracks.

Version 0.4.1 (23 November 2026)
--------------------------------

All changes since version 0.4.0.

FIXED

- Save Sample and Save Project: Do It! (B3) shows the folder page again,
  so you can pick the folder and the drive. In 0.4.0 the page did not
  show: the first B3 seemed to do nothing, the second B3 saved into the
  default folder (Samples/User or Projects/User on Internal, or the
  Projects folder on the SD card), and after the first B3 the ENCODER
  seemed to stop working.
- Monitor On: from start-up, you hear the input without the Knob FX and
  the master effects. Before, you heard these effects on the input until
  you opened SAMPLE RECORD one time.
- Stems Separation: when the internal storage is too full, the screen tells
  you to save the project to the SD card and load it again. It showed only
  "Not enough space", without what to do.
- Stems Separation works with a sample name that holds " * : < > ? \ or |,
  and with a long sample name that has an accent (é, ü). The split failed:
  the SD card did not accept the stem file name. The stem names get "_" in
  place of these characters.
- Stems Separation: when a split file is missing on the SD card, the screen
  shows which file and where ("Not found: autorun/split/spl4h.bin"). It
  showed only "Split files missing".
- The mod screens show names with accents and other special characters
  (é, ü, ñ, €) correctly. "café" showed as "cafÃ©".
- Time Sig Per Seq: a loaded project gives each sequence the right length
  for its time signature. In 0.4.0 a sequence in for example 7/8 could
  load with the length of 4/4 bars, so it played too long.
- Pad View and Track View: each note of a pad shows as its own block. In
  0.4.0 two notes side by side, or a note inside a long note, showed as one
  block, so you could not see the second note. In the Track View with very
  many notes, the last notes did not show.

FIXED (STOCK PROBLEMS)

- Resample: a second pad push on the "Select pad" screen does nothing.
  Stock started a second render, and the MPC froze on the progress bar.

Version 0.4.0 (22 November 2026)
--------------------------------

All changes since version 0.3.0.

HIGHLIGHTS

- Stems Separation: split a sample into drums, bass, vocals and other,
  on the MPC itself.
- Load Kit from Sample Select: browse kits as samples, also the .xtd drum
  tracks of MPC 3 expansions.
- Pad mutes per sequence: each sequence keeps its own pad mutes, as the
  track mutes.
- Time signature per sequence, for example A01 in 4/4 and A02 in 3/4.
- Multi Select: change several pads at once, on the SAMPLE screen and in
  the Mixer.
- Step Edit: mute single notes, and Humanize a programmed beat so it
  sounds played.
- ERASE + pad: erase several pads at once, also their notes in all
  sequences. It also works on the SAMPLE RECORD screen.
- Export: build the file names from blocks: project, sequence, BPM and
  date. Each sequence gets its own file name.
- Screen Mirror for blind users: the screen reader of the computer reads
  the MPC screen aloud.
- Pad FX on the input, and the FADER can send a MIDI CC.

NEW FUNCTIONS

- USB Click Repair (Beta): in Settings. It repairs the short
  clicks in the USB audio input that some phones send (reported: Google
  Pixel 8a). Default Off. Idea from USB DeClick by odeo0.
- Pad FX on the input: put the stock Pad FX (for example Beat Repeat) on
  the Input FX page. The Pad FX pads then work on the input and the main
  mix at the same time.
- The FADER can send a MIDI CC: select MIDI CC in the FADER menu. Set
  the CC number and the channel on the Overrides page (B2) of the FADER
  menu.
- Time signature per sequence: in Settings, set Time Sig to Per Seq. Each
  sequence keeps its own time signature (for example A01 in 4/4, A02 in
  3/4). SHIFT + K2 on the SEQ screen changes only the current sequence.
- Screen text for blind users: over the USB cable, the screen reader of
  your computer reads the MPC screen aloud. Open
  http://mpc-sample.local:7410/speak in a browser. It reads the screen
  name, the selected item, the knob values, the file names in the
  browsers, each character that you type, the Step Edit cell under the
  cursor and what is muted. Other tools can read the text at /a11y.txt.
- Load Kit from Sample Select: the list also shows kits (.xpm, .xtd and
  .mpcsample). B3 or the ENCODER loads the kit. When the track has
  samples, the MPC asks: Replace, or New Track (one UNDO removes the new
  track and the kit). A kit with a preview file in [Previews] plays it.
  SHIFT + K1 shows All, Audio (samples only) or Kits; the MPC keeps your
  last choice.
- Load Kit also loads a .xtd drum track (MPC 3 expansions, for example
  from an MPC Live 3): it loads the samples of the first layer of each pad.
- Stems Separation: separate a sample into stems (Drums, Bass, Vocals,
  Other), on the MPC itself. Push SAMPLE, select the pad, then SHIFT + B3.
  Each stem goes
  to its own pad, or Merge puts the stems that you keep on one pad (for
  example an instrumental without the vocals). Fast or High quality. The
  chops of the sample stay on each stem. One UNDO removes the stems. You
  can also put Stems Separation on a SHIFT + pad (Settings > Shortcuts).
- ERASE + pad can also erase the notes and automation of the pad in all
  sequences: set Events on (B2) in the ERASE PAD window. The window shows
  the sequences that have notes of the pad. The MPC keeps your last
  choice. It also works on the SAMPLE RECORD screen, so you can remove a
  To Seq take in one step.
- ERASE PAD for several pads at once: in the ERASE PAD window, push more
  pads to add them (also from other pad banks). Do It! erases all of them,
  and one UNDO brings all of them back. The chosen pads light red.
- Mute notes in Step Edit: select notes in the Pad View or Track View and
  push MUTE. The notes stay but do not play, and they show grey. MUTE
  again on the same notes plays them again. With Mute Type Audio, the pad
  stops at a muted note. Notes of a pad or track that a mute or a Solo
  silences also show grey.
- Humanize in the Pad View (SHIFT + B3): small random changes to the
  timing, velocity and length of the notes, so a programmed beat sounds
  played. Feel keeps the strong beats steady and adds a slow drift;
  Eagerness puts all notes ahead of or behind the beat. Shuffle until you
  like it, then Done; Cancel puts the notes back. Idea by planjm.
- Multi Select: change several pads at once. On the SAMPLE screen, hold
  SAMPLE and hold a pad for 1 second, then add pads with SAMPLE + pad. A
  knob turn, the Key and the KEYS root note then set the same value on all
  selected pads. One UNDO puts all of them back. Settings can turn it off.
- Multi Select in the Mixer: on the Pad, Track and Submix pages, hold PAD FX
  and hold a pad for 1 second, then add pads, tracks or submixes with
  PAD FX + pad. K1 then moves the volume of all of them by the same dB, K2
  sets the same mute group and K3 the same Out. One UNDO per turn.

CHANGED FUNCTIONS

- SEQ mode, SEQ + pad and COPY of a sequence: the current sequence is
  magenta, a sequence with events is dim magenta. Before, they were green
  and yellow, the same green as the tracks in Track Mute.
- Submixes 2-8 that no pad or track goes to use less CPU.
- When a file in the autorun folder is not the file of the release zip,
  SampQOL does not start (as before). The file autorun/logs/events.log
  then shows "pin check failed".
- Chop Mode Extract: the recorded chop notes go to the new chop pads, in
  every sequence (K3 Events Yes). Before, they stayed on the chopped pad.
  With Replace, the MPC removes the old notes of the replaced pads.
- Load Project: the ENCODER push on a .xpm or .xtd file loads the kit, as
  B3 Load Kit.
- Rec Quantize popup (SHIFT + PAD 10): K1 (Swing) shows and sets the
  swing of the recorded notes (50 to 75 %). It is the Time Correct Swing,
  which Note Repeat also uses. Stock shows it only as a bar on the Time
  Correct screen (SHIFT + PAD 14).
- More Undo steps: the KEYS root note (SAMPLE, Tune page, SHIFT + K1),
  the Tuner Apply, a pad mute or unmute in Mute mode (as on the Pad
  Mixer), and in the Mixer a turn of K3 (Out) or of the track or submix
  mute group (K2). Auto Key is no Undo step of its own: the first Undo
  after a recording or a load removes the new sample, and its key goes
  with it.
- Pad View and Track View: with the FADER on Zoom, SHIFT + FADER zooms the
  bars (as SHIFT + K3) and the FADER the rows. Settings > Fader Overrides >
  Fader Zoom swaps them.
- Pad View and Track View: Bars zooms from 1/4 bar (a column = 1/64) to 32
  bars (a column = 2 bars). Was 1 to 8 bars.
- SHIFT + PLAY loops exactly the selection, also a part of a bar (for
  example 2 beats or one step), in all time signatures. Before, it looped
  whole bars of 4/4: in 5/4 it also played the next bar, in 3/4 the bar
  before.
- Settings: the groups open and close, so the list is short. The MPC keeps
  the groups that you opened. On a new install, all groups are closed.
- CPU/RAM Monitor: a new install uses Warn Only. The bar then shows only
  when the audio processing is near its limit for 3 seconds, when the RAM
  is almost full, or after an audio dropout. Your saved setting stays.
- To Seq and Looper: with the metronome set to Record, you hear the click
  during the whole take, also in each Looper pass. When the loop only
  plays, the click stops.
- Looper (SAMPLE RECORD): when you set Looper on, K2 (the recording
  length) goes to Free. When you set K2 to Seq, Looper goes off.
- To Seq: while you record on a pad, you do not hear the old take of that
  pad. Only a Looper layer plays the old loop, so you can play on top of
  it. Idea by macdonaldster.
- Export: the file names have the sequence, for example
  "MyTrack - S02 Verse - Tr01 - Drums.wav", so you can export all
  sequences of a project. Before, the second sequence asked "File exists"
  and wrote over or next to the files of the first. The row File Name sets
  the parts of the name and their order: Project, Sequence, BPM and the
  date (YYMMDD or YY-MM-DD). It replaces the row BPM in Name. B3 Export
  first shows the name: you can change it or add text. Settings > Time
  Zone sets the local date (the MPC clock runs in UTC).
- Name screens (Save Sample, Save Project, Rename): you can type "_".
- Pad mutes per sequence, as track mutes: each sequence keeps its own pad
  mutes. A pad that you mute is muted only in the current sequence. Before,
  a pad mute stayed on in all sequences, and a recorded pad mute could
  stay on in the next sequence.
- Settings > Ask Before Erase Pad has a new value, Pads With Events:
  ERASE + pad asks only for a pad that has notes or automation in a
  sequence. It is the default for a new install; your saved setting stays
  (On is now Always). Off is the stock ERASE + pad: the MPC erases the
  sample at once, without a question.
- Sample Select: a pad with a sample now plays its own sound (Own Sample).
  The selected pad or an empty pad plays the file. This is the new setting
  for all users, also after an update. For the old way, turn SHIFT + K2 to
  the left (Preview). The MPC keeps that choice.
- Pad View and Track View: a note that you played a little early belongs
  to the grid line where you see most of it. The cursor and a selection
  take it there. A short note stays in the cell where you see it.
- Pad View: the small + shows only on notes that you cannot see apart (two
  notes of a pad at almost the same time). Before, at Bar zoom it showed on
  almost every note.

FIXED

- Screen changes show no other screen in between: PAD FX to the Mixer and
  back to SEQ or SAMPLE RECORD, Pad View, Track View, Settings, the Export
  page, the Input FX page, the Mixer pages (B1, B2) and a quick SEQ tap on
  the SAMPLE screen. Before, another screen, an empty page or the sequence
  name could show for a moment.
- PAD BANK + ENCODER: the pads without a track stay off while you turn.
  Before, they could light up for a moment at each step.
- A pad colour that you give with Rename stays after a project load and
  after a restart. Before, the pads of the current track went back to the
  default colour.
- Pad View and Track View show the bar lines, bar numbers and position of
  the time signature of the sequence. Before, they showed bars of 4/4 in
  all time signatures.
- New track: the pads with a sample are blue, as on the other tracks. Before,
  they were green on the SAMPLE screen (the colour of the track pick and
  Track Mute). A project with these green tracks gets blue pads when you
  load it.
- To Seq with Looper on: you hear the first click of the COUNT-IN. Before,
  the first click (and all sound for a short moment) was often lost when
  you tapped the pad.
- To Seq and Looper: a take gets the tempo of the sequence. With Warp on
  in mode Pitch, it plays at the right pitch and speed. Before, the MPC
  guessed the tempo of the take, and the take could play out of tune and
  too fast (for example half a semitone and 4 BPM).
- Rename a track, submix, pad or sequence: an ENCODER push goes to the
  next character, as in stock. Before, the push did nothing.
- SEQ mode: the pads show which sequences have events at once. Before, the
  first time after a new or loaded project, all pads lit, and after a
  recording or an Undo a pad could show the old state until PLAY, STOP or
  a pad press.
- SAMPLE screen, Pad FX and Flex Beat with the KNOB FX bar open: SEQ + pad
  changes the sequence and you stay on the screen. Before, SEQ opened the
  SEQ screen.
- Chop Mode: when you go to SEQ and back to SAMPLE, the SAMPLE screen
  shows the bank of before Chop Mode. Before, it showed bank A, and you
  had to find the sample again.
- COPY on the same track, B3 Replace: each destination pad gets its own
  copy of the sample, as in stock. Before, the pads shared one sample, and
  a chop change on one pad changed the chops on the other pads too.
- When the internal storage is full, a project save keeps the pad names and
  track MIDI channels of before. Before, a save on full storage could lose
  them.
- Looper with a long loop: the MPC uses much less memory when it puts the
  passes together. Before, a loop of almost 3 minutes used more than
  100 MB, and with little free memory the MPC could freeze.
- A home or export folder typed by hand in mpcqol.conf without a "/"
  opens the normal folder. Before, the MPC could crash when you opened the
  folder pick in QOL Settings or Export.

FIXED (STOCK PROBLEMS)

- Chop Mode: your chops stay after a restart, also when you made no other
  change after them. Stock did not save chop changes in the project, so
  the next Chop Mode chopped the sample again and your own chops were lost.
- Chop Mode: a pad saved with Chop Type Threshold keeps its slices after a
  load. Stock saved the wrong Threshold value, so the pad got other slices
  (for example 63 in place of 21).
- A pad mute with Mute Type Audio (Mute mode, Pad Mixer, Solo) fades the
  pad out in a few ms, without a click. Stock stopped the sound at once,
  with a click.
- A track mute with Mute Type Audio also fades a pad with Out set to an
  output, without a click. Stock stopped that sound at once, with a click.
- Chop Mode with Note On: when you release a pad, the slice of the next
  pad that you hold keeps playing, also in a recording. Stock stopped that
  slice too, so both slices went silent.
- Chop Mode recording with Rec Quantize: two different chops on one step
  (for example a kick and a hi-hat) both stay when the pad is Poly. Stock
  kept only the last chop. With Mono, the last chop replaces the other, as
  you hear it.
- In SEQ mode, ERASE + pad clears that sequence, and the current sequence
  stays, also while it plays. Stock selected the cleared, empty sequence:
  it played next, and a COPY right after it copied the empty sequence.

KNOWN ISSUES

- A project with a different time signature per sequence opens with one
  time signature for all sequences on a stock MPC Sample, and with Time Sig
  set to All.
- Without SampQOL (also on the MPC Live), the pad mutes of each sequence
  do not play. The pads have the mutes of the save in all sequences.
- Mute notes uses the probability of the note: a muted note has probability
  0, and unmute sets it to 100 %. The MPC Sample has no probability, so you
  do not lose anything there. On an MPC with probability (MPC Live, One, X):
  a muted note shows 0 %, and a note that you mute and unmute on the MPC
  Sample loses its old probability.
- Without SampQOL (also on the MPC Live), a Chop Mode recording with
  Note On can stop a slice too early: at the end of the slice before it.

Version 0.3.0 (14 November 2026)
--------------------------------

All changes since version 0.2.0.

HIGHLIGHTS

- Effects on the input: put up to 3 insert effects on what you record,
  for example a compressor on a synth. What you hear is what you record.
- 16 USB Outputs: send each track or submix to its own channel in your
  DAW (USB 3-18), and record all tracks at once.
- Load Kit loads the samples of a drum program (.xpm) from the MPC
  software or an MPC Live, One or X.
- Looper: while you record, you hear the passes that you already
  recorded.
- Two more insert effects: AIR Lo-Fi and AIR Pitch Shifter.
- Key detection: the Tuner finds the key of a sample, and a new sample
  gets its key at once (Auto Key).
- Screen Mirror: see the MPC screen live in a browser on your computer,
  over the USB cable.
- Erase automation in the mixers: hold ERASE and move the control.
- Pad View and Track View: the FADER zooms from 1 to 16 rows.
- COPY can swap two pads, also between two tracks.
- Projects go to the SD card by default, and you can load one project
  after the other without "Insufficient space on drive".
- Export Stems: each stem has only its own track.
- Knob FX Bypass on B3: B3 turns the Knob FX on or off while the KNOB FX
  bar shows. This changes B3 (see CHANGED FUNCTIONS); Settings can turn
  it off.

NEW FUNCTIONS

- Key detection in the Tuner: B2 Key shows the key of the sample on the
  selected pad, for example "A min". B3 Apply saves it as the key of the
  sample. The key goes into the project and the WAV file.
- Auto Key: a new sample from Sample Select, Sample Record or Resample gets
  its key at once. On or off in Settings.
- Sample key by hand: SAMPLE, Tune page, SHIFT + K2 (Key).
- Tuner K2 / K3: set the tune (Semi / Fine) of the selected pad while you
  read its note.
- Delete Folder: delete a folder on the SD card, with all files in it,
  from the MPC. SAMPLE SELECT, External, select a folder, SHIFT + B3. The
  MPC asks first. A folder with the loaded project cannot be deleted.
- Screen Mirror: see the MPC screen live in a browser on your computer,
  for tutorials and videos. Connect the USB cable and open
  http://mpc-sample.local:7410. Nothing to set up.
- Effects on the input: put up to 3 insert effects on what you record,
  for example a compressor or a filter on a synth at the rear input. What
  you hear on the input is what you record. SAMPLE RECORD, SHIFT + B2
  opens the new Input FX page. Before, only the Knob FX could go on the
  input.
- Sleep (Settings): after 5 to 30 minutes with no input, the screen and
  all pad and button lights go off, to save the battery. Any button, pad
  or knob wakes the MPC, and that first touch does nothing else. The MPC
  does not sleep while it plays or records.
- Input strip in the Ch. Mixer: the far left strip sets the input volume
  (K1 or the FADER) and shows the input level. The volume is in the
  monitor and in the recording. SHIFT + B1 (Inserts) opens the Input FX
  page, and B1 (Back) brings you back to the Ch. Mixer.
- Mixer: hold ERASE and move a control to erase its recorded automation
  in this sequence: volume, pan or mute in the Ch. Mixer and Pad Mixer,
  effect on/off and effect knobs on the insert and effect pages. All
  erases all automation of that track, submix or pad.
- Load Kit loads the samples of a drum program (.xpm) from the MPC
  software or an MPC Live, One or X into the current track. Only the
  samples: not the insert effects, not the effect settings and not the pad
  settings.
- Two more insert effects. AIR Lo-Fi (group Harmonic) makes a sound
  lo-fi: bit depth, sample rate and clip. AIR Pitch Shifter (group
  Modulation) changes the pitch of a pad, track, submix or the master and
  keeps the length (Tune changes both).
- 16 USB Outputs (Settings): the MPC sends tracks and submixes to a
  computer on 16 more USB audio channels (USB 3-18), as separate
  outputs in your DAW. Select USB 3 to USB 18 (mono) or a pair with K3
  (Out) in the Mixer. A + after the output (USB 5+) shows that another
  track or submix also plays on it. The setting applies after a restart.
- Step Edit: SHIFT + PLAY with no selection and no loop can start at the
  cursor, not at the playhead (Settings "Shift+Play Starts").
- Settings: Tap Tempo Light. Blink makes the TAP TEMPO light flash with
  the tempo, as stock. Dimmed (default) keeps it on, a little dimmed.
- Settings: Pad View Order and Track View Order put pad 1 or track 1 at
  the top (default) or at the bottom, as on the pads.

CHANGED FUNCTIONS

- B3 works differently while the KNOB FX bar shows: B3 now turns the
  Knob FX on or off (Bypass), on every screen (also PAD FX and the
  Tuner). Orange frame = on, orange box = off. Before, B3 did the
  function of the screen under the bar (for example Looper on SAMPLE
  RECORD). SHIFT + B3 still does that function. This is on by default.
  To get the old B3 back: Settings > Knob FX B3 Bypass > Off.
- STOP two times ends the SHIFT + PLAY loop, as PLAY does.
- Pad effects record automation: with SEQ RECORD + PLAY, the knobs on the
  effect page of a pad effect record their moves, as on a track or a
  submix. ERASE + knob on that page erases them. Before, a pad effect
  recorded nothing.
- Root note for KEYS moved to the Tune page of SAMPLE: SHIFT + K1 (Root),
  next to the new Key (SHIFT + K2). SHIFT + K1 on the Play page is stock
  Mono/Poly again.
- Stock key guess off: stock guessed a key for every sample on each load,
  mostly wrong and also on drum hits. A loaded sample keeps the key of its
  file. A new sample gets its key from Auto Key; set or detect a key with
  the Tuner or on the Tune page.
- 16 LEVELS: SAMPLE sets 16 Levels off and gives back the normal pads.
  Before, SAMPLE did nothing in 16 Levels (stock).
- Pad View: a small + on a note shows two or more notes of that pad in one
  cell, for example a double note at the loop end after a recording.
  ERASE at the cursor then clears them one by one, and the note that is
  most on time stays.
- SHIFT + PAD BANK: the track grid shows after 0.3 seconds, as the
  sequence grid. A quick tap (one pad bank back) shows no grid.
- Rec Quantize strength: the Rec Quantize popup (SHIFT + PAD 10) sets the
  strength on K2 (Q Str, 0-100). Below 100, a recorded note moves only
  part of the way to the grid. The project keeps the value. Time Correct
  always uses 100.
- 16 Levels Scale: while a Chord plays, the pad stays in Poly, so you
  hear all tones. Before, a Mono pad played only one tone of the chord.
- Looper: while you record, you hear the passes that you already
  recorded. Before, you heard only the input and recorded "blind".
- Looper: record again on the same pad, and the new take goes on top of
  the old loop as a new layer. Before, the new take replaced the old loop.
  One Undo removes only the last layer. With Looper off, a new take
  replaces the old loop, as before.
- Looper: the loop starts on the start of the sequence loop, also when you
  started to record in the middle. Thus a play from the start has the full
  loop in the first pass.
- Looper: a tap on another pad stops the take, as a tap on its own pad.
  Before, it chopped the take, and the passes were not merged.
- Projects go to the SD card by default: Settings PROJECT Start Drive is
  External. A project on the SD card keeps the internal storage free. If
  you changed Settings before, your Start Drive stays.
- SAMPLE RECORD: SHIFT + B2 now opens the Input FX page. Before, it set
  Rec Input Effects on or off. The Knob FX no longer plays on the input:
  you hear and record only the effects that you put on the Input FX page.
  Rec Input Effects in the stock Input Config menu does nothing. B2 on the
  page turns all input effects on or off (Input FX On or Off). Off = you
  hear and record the input dry.
- COPY (SHIFT + ERASE) to one pad that has a sample, on the same track or
  on another track: you can also swap the two pads (B2 Swap). The notes
  stay on their pads.
- The erase windows (ERASE + knob, fader or pad) show "No automation to
  erase." when there is nothing to erase. Stock showed nothing.
- The erase window tells what it erases: ERASE PAD AUTOMATION, ERASE
  TRACK AUTOMATION or ERASE SUBMIX AUTOMATION.
- The Ch. Mixer sets the MIDI channel of a track too (SHIFT + K3 on a track
  strip), as the Track page.
- A muted track or pad also sends no MIDI notes. With Mute Type Audio,
  a MIDI note that sounds stops when you mute.
- A track with its own MIDI channel follows Pad MIDI Out in MIDI Config
  (Always, When Empty, Never). Before, all its pads always sent MIDI, so
  the pads with a sample also played the external synth. After the
  update from 0.2.0, your synth can follow the tempo but play no notes:
  then Pad MIDI Out is When Empty or Never. Set it to Always (the stock
  default) and all pads send MIDI again.
- Chop Mode opens at once on a sample without chops, also on a long
  sample: the Chop Type is Manual, with one slice. Stock starts a
  Threshold chop there, and that takes long. For an auto chop, turn K3 to
  Threshold or Regions.
- Settings: Shift+SEQ is a Shortcuts line. It opens the Track View
  (default), the Pad View or another screen.
- Settings: Shift+PAD FX has a third choice, Last Used. SHIFT + PAD FX
  then opens the screen that you used last: Flex Beat or Pad FX.
- Settings: SHIFT + ENCODER goes from group to group, so you find a
  setting faster in the long list.
- Pad Mixer: a pad strip shows the pad colour that you give it with
  Rename. A pad without its own colour stays white.
- Pad View and Track View show 1 to 16 rows (Settings: Pad View Rows,
  Track View Rows). The FADER zooms the view: up = fewer, bigger rows
  (Fader Overrides: Pad / Track View = Zoom, the default for a new
  install).
- Fader Overrides: one page sets what the FADER does in Sample Select and
  Load Project (Scroll), in Pad View and Track View (Nudge or Zoom) and in
  Pad FX with Fixed on (Effect Mix). Fader Menu: the FADER does what you
  set in the FADER menu. Open it with B2 in the FADER menu, or in Settings
  (SYSTEM). It replaces the setting Fader Scrolls List. Your saved choices
  stay.
- Automate: a filter fade on many tracks can use one filter on a submix in
  place of one filter per track. The filter comes only at Do It!.
- The USB audio output to a computer is about 5 ms later than before
  (all USB channels). This prevents short gaps of silence. Your DAW does
  not know this delay: if a recording from the MPC is late, set a
  recording offset in the DAW.

FIXED

- Tuner on SAMPLE RECORD: a pad selects the pad for Apply. Before, a
  pad started a recording under the Tuner.
- Explode, Dup. Track (To Submix) and Chop Mode Extract (To Track): when
  the effects cannot be copied, nothing changes and a popup tells you
  ("FX Cannot Be Copied"). Before, the new tracks were made with only a
  part of the effects. If a copy still fails, the popup says "Press Undo".
- Effect page: each ENCODER step changes the value, in the two directions.
  Before, some knobs did not move with the ENCODER, or only to the left
  (for example Output and Ratio on the Bus Compressor).
- To Seq and Looper: a take plays exactly on the beat where you played it.
  Before, it played about 9 ms late (the record delay of the input).
- Save Project: when you save a loaded project with the same name, the
  MPC saves over that project. Before, it could save a new copy in another
  folder. The next load then opened the old project, without your changes.
- Home Folder: Sample Select stays in the folder where you load a sample.
  Before, each load with the ENCODER went back to the Home Folder.
- Internal storage: the project safety net gives back the space of old
  samples. Before, old QOL-Recovery projects and a New Project kept them
  on the internal storage, and the MPC showed "Insufficient space on
  drive" often. Now only the newest QOL-Recovery project stays, unless
  you saved over it.
- Load Project: you can load one project after the other. Before, the
  project safety net kept the samples of the previous project on the
  internal storage, so the next load showed "Insufficient space on drive"
  and the open project was then empty.
- Resample one pad (B2 Pad): the new pad keeps the KEYS root note of the
  pad that you resample. Before, it went back to the default root, so a
  MIDI keyboard or Scale played the new pad at another pitch, for example
  much higher.
- Resample one pad: Redo keeps the settings of the new pad (KEYS root
  note, route, Mute Group, Mono/Poly, volume). Before, Redo set them back
  to the default values.
- New Track: a new track starts with the default settings, as a new drum
  track on an MPC: no insert effects, pan in the centre, default volume,
  output to the Master. Before, it took the settings of the last track, so
  for example a last track panned to the left made every new track play
  only on the left.
- Export Stems: each stem has only its own track, also when the sequence
  has recorded track mutes (for example after Song > Export > Sequence).
  Before, the recorded unmutes of the other tracks played in each stem, so
  every stem was the full mix.
- ERASE + pad in Track Mute, and ERASE + FADER on Track Volume: All
  erases all automation of that track in the sequence: track mutes, Track
  Volume and the automation of all its pads. Before, All did not erase the
  track mutes, and with the FADER it erased the automation of a pad.
- ERASE + knob, All: also erases the automation of the Insert FX of the
  pad. Before, that automation stayed.
- Delete an insert effect in the Mixer: one UNDO puts back the effect and
  its automation. The on/off automation of the slot goes too, so a new
  effect in the slot does not switch on and off by itself. Before, UNDO
  took two steps.
- COPY (SHIFT + ERASE): a pad that you push while you still hold SHIFT is
  a COPY destination. Before, SHIFT + PAD 7 opened the Tuner and the copy
  did not happen. This was also so for each pad with a Shortcuts function.
- A track that goes (Delete in Track View, or Undo / Redo of New Track,
  Dup. Track or Explode): its MIDI notes that sound stop. Before, a note
  stayed on at the external synth.
- MIDI out: a 16 LEVELS Scale pad with a Chord on a track with MIDI
  Glob. sends one note per press, as stock 16 Levels. Before, it sent one
  note for each chord tone and only one note-off, so notes hung on the
  synth.
- MIDI out: on a track with its own MIDI channel, 16 LEVELS Scale or Tune
  with NOTE REPEAT (also with the Arp) ends each note. Before, when you
  released the pad before NOTE REPEAT, the last note stayed on at the
  synth, also after STOP.
- Sample Record To Seq with a loop (SHIFT + PLAY): the recording and the
  note stay in the loop, at the time that the recording starts. Before,
  the note went to bar 1, outside the loop.
- SHIFT + PLAY starts the loop safely. Before, the MPC sometimes crashed
  after SHIFT + PLAY.
- Chop Mode: when you close it, the SAMPLE screen shows the pad bank of
  before Chop Mode again. Before, it stayed on the last slice bank, far
  from the bank of your sample.
- Track View: SHIFT + ENCODER moves the cursor track smoothly, also when
  you turn fast. Before, the cursor sometimes jumped back one track for a
  moment.
- Track View: the pad that you hit turns yellow, as on the SAMPLE screen.
  Before, only some pads turned yellow.
- Load Kit on a .mpcsample kit loads the kit into the current track. The
  other tracks and the notes stay, and one UNDO removes the kit. Before, it
  removed all other tracks and the notes.
- Automate: your own volume or filter value in a sequence without the
  fade stays after the next start, also when you made the sequence with
  the fade longer. Before, it could go back to the old value when the
  project saved with the faded sequence selected.
- Sequence change while the MPC plays, with many tracks: no more short
  gaps on the USB audio output. Before, a late change made a gap of
  silence on the computer.

FIXED (STOCK PROBLEMS)

- MIDI Program Change follows MIDI In Channel in MIDI Config. With a
  channel set, a Program Change on another channel does not change the
  sequence. Stock changed the sequence on all channels.

KNOWN ISSUES

- A pad with Out set to a submix or an output still stops at once (with
  a click) when its track gets an Audio Mute.
- 16 USB Outputs On: the MPC needs a few seconds more to start.
- A project with a track or submix on a USB output: with 16 USB Outputs
  Off, or on a stock MPC Sample, the load shows "Unsupported Outputs".
  RESOLVE sets these outputs to the Master.
- Without SampQOL, a track with its own MIDI channel sends the 16 Levels
  source note, not the real note. A track with MIDI Off sends as MIDI
  Config sets.
- Without SampQOL, a pad mute always sounds as Mute Type Audio.
- Without SampQOL, a pad with Stereo plays both channels.
- Without SampQOL, the track mutes of each sequence do not play (also
  after Song Export). All tracks sound.
- "Insufficient space on drive" is about the internal storage, not the SD
  card. See Troubleshooting in the MANUAL.


Version 0.2.0 (8 November 2026)
-------------------------------

All changes since version 0.1.5.

HIGHLIGHTS

- Tuner: tune a sample or an instrument on the MPC. SHIFT + PAD 7 shows
  the note and how many cents it is off. Apply sets this note as the root
  note for KEYS, so a MIDI keyboard plays the sample in tune.
- Sidechain with the Mother Ducker: one sound makes another sound softer
  each time it plays, for example the kick and the bass. Put Mother Ducker
  Input on the sound that controls it and Mother Ducker on the sound that
  gets softer (Insert FX, group Dynamics).
- Two more insert effects: AIR Compressor and AIR Stereo Width.
- Duplicate a track: Dup. Track copies a track to a new track directly
  after it, with all its pads, samples and effects. You select if the
  notes and the automation go along too.
- Mute Type: select how a mute sounds. Audio stops the sound at once.
  Event lets the notes that already sound ring out.
- Mute groups: tracks (or submixes) in the same group mute and unmute
  together, for example all drum tracks with one push.
- Track mutes without a click: a muted track fades out in 5 ms, also when
  the sequence changes.
- MIDI out for each track: each track can play its own external synth, on
  its own MIDI channel. Notes from Scale, Tune and KEYS go out as the note
  that you hear.
- Stereo for each pad: play only the left or the right channel of a stereo
  sample, or a blend of the two.
- Record the rear inputs and the USB audio from a computer at the same
  time (Sample Record, Source "Rear+USB"). No more switching between them.
- Fades for each sequence: an Automate fade (volume or filter) plays only
  in the sequence where you wrote it. The other sequences keep their own
  level.
- Song mode, faster: with Quick Add (Settings > Song Pads), one pad push
  puts its sequence in the song. In stock you push the pad and then B3.
  Clear All (SHIFT + B2) empties the song in one step.
- Chop Mode: Chop Type Regions and Threshold make up to 128 chops (all 8
  pad banks). Before, the limit was 64. Set the most Threshold slices in
  Settings (Threshold Max Slices: 16, 32, 64 or 128, default 16).
- Loop a part: the selection loop of Step Edit (SHIFT + PLAY) keeps
  playing on every screen, and comes back after STOP.
- Less "Insufficient space on drive": after an edit, the MPC removes the
  old copy of a long sample at once.

NEW FUNCTIONS

- Tuner: SHIFT + PAD 7 shows the note and cents of the mic, the rear
  input, the USB audio or the MPC output (Resample). The last note stays
  in grey. Apply sets the played note as the KEYS root note of the pad
  (shown on the screen), with every source. SHIFT + PAD 7 was Double
  Speed: set it back in Settings > Shortcuts.
- Input monitor without the Knob FX: with Rec Input Effects (Input FX) Off
  you hear the input dry. With On you hear the Knob FX one time, as in the
  recording. A change of Monitor (Off, Auto, On) fades, with no click.
- Source "Rear+USB": record and monitor the rear inputs and the USB audio
  from a computer at the same time. No more switching between them. In
  Sample Record (K1), Input Config and the Tuner.
- Insert FX list: 4 more effects. Dynamics has AIR Compressor, Mother
  Ducker and Mother Ducker Input. Modulation has AIR Stereo Width.
- Mother Ducker: put Mother Ducker Input on the sound that controls it
  (for example the kick) and Mother Ducker on the sound that gets softer
  (for example the bass). Set the same Bus (1-8) on both. Effect page:
  K1 Bus, K2 Threshold, K3 Ratio; SHIFT: Attack, Release, Soft Knee.
  The Mother Ducker only makes the sound softer: it adds no level.
  The effect page shows the other part on the same bus, for example
  "Input: A01 Kick" or "No Input on Bus 2". The Mother Ducker page also
  shows its gain reduction ("GR -10" and an orange bar).
- AIR Compressor starts neutral (0 dB, 1:1). Effect page: K1 Threshold,
  K2 Ratio, K3 Mix; SHIFT: Attack, Release, Output.
- AIR Stereo Width: K1 Width, K2 Level Trim, K3 Pan Trim; SHIFT: Low, Mid,
  High.
- Knob FX: hold KNOB FX and turn the ENCODER to change the effect on the
  screen you are on. The effect changes when you release KNOB FX, with a
  short fade and no click. A short push of KNOB FX sets Knob FX mode on
  or off when you release it.
- Fine-tune an effect with the ENCODER: open an insert effect in the
  Mixer (for example a Reverb on a pad) and turn K1, K2 or K3. Then the
  ENCODER changes that knob in small steps. Push the ENCODER to go to the
  next knob (SHIFT + push: the previous knob). This also works on the EQ
  page, the Tail page, the Scale bar and the Kill EQ page. Before, the
  ENCODER did nothing on an effect page.
- EQ page: SHIFT + B3 = Bypass. All pads play without the EQ, to compare.
  Bypass goes off when you leave the EQ page.
- Mixer: the Pad page has the row EQ under the 4 slots. B3 or the ENCODER
  opens the EQ page of the pad. PAD FX goes back to the row EQ.
- Stereo for each pad (Play page, SHIFT + K3): a stereo sample plays only
  its left or right channel (mono, in the centre), or a blend of the two.
- New setting "Mute Type" (group SEQUENCE): how a pad mute and a track
  mute sound. Audio (default) stops the sound at once. Event stops only
  the new notes, and the notes that sound play to their end. It is for
  Mute mode, the Pad Mixer, Track Mute, the Ch. Mixer and Explode. Track
  Mute uses Audio by default. In 0.1.5 it sounded as Event.
- Mute groups for tracks and submixes: tracks (or submixes) in the same
  group mute and unmute together. Set them with K2 (Trk Grp, Sub Grp) on
  the Mixer. K2 on the Pad page (Pad Grp) is the stock pad Mute Grp.
  On the Ch. Mixer and the Pad Mixer, SHIFT + K2 sets the group of the
  selected strip. Track Mute shows the group of each track.
- MIDI out: each track can have its own MIDI channel (on the Mixer, Track
  page). A Scale, Tune or KEYS note of that track goes out as the real
  note, also chords, live and in the recording. One track plays one part
  of an external synth. Off: the track sends no MIDI. Global: the track
  follows MIDI Config, as in stock. The track grid shows the channel.
- Dup. Track: a copy of a track, directly after the track. All pads,
  samples, effects and routes stay. With Events On (B2) the events
  (notes and automation) of all sequences go along too. In the Track View,
  SHIFT + B3 (Dupl/Expl) asks first: B2 Dup. Track or B3 Explode.
- Song mode: SHIFT + B2 (Clear All) removes all sequences from the song
  at once. UNDO brings the song back.
- Song mode: with Settings > Song Pads = Quick Add, a pad inserts its
  sequence into the song at once (no B3).
- Song mode shows the name of each sequence after its number, for example
  "A01 Intro".
- Automate: Remove deletes the fade of the selected target (Volume, LP
  Filter or HP Filter) in the selection. Remove All (SHIFT) deletes all
  fades of the selected tracks in the sequence. One UNDO brings them back.
- Selection loop: the loop stays on every screen and after STOP. SHIFT +
  PLAY plays it again, also with SEQ RECORD. PLAY plays from bar 1 and
  ends the loop.
- Track Mute: hold SEQ and push a pad to select a sequence. Track Mute
  stays on.
- Select a track: the grid title shows the track that you will get, for
  example "Track 04". This also shows on the Mixer, which has no track
  label.
- Pad Mixer: a pad that you play selects its strip.
- Pad View: with Steps on, hold SAMPLE and push a pad to select that row.
  Steps stays on. While you hold SAMPLE, the pads light as on the SAMPLE
  screen.
- Chop Mode: Chop Type Regions also gives 128 regions. Threshold makes up
  to 128 slices (all 8 pad banks): set the most in Settings > Threshold Max
  Slices (16, 32, 64 or 128; default 16, as stock).
- Chop Mode: when you tap the 16th chop of a pad bank, the next pad bank
  shows at once. Tap the next chop on its first pad.
- New setting "Mixer Opens On" (group FX & AUTOMATION): the page that the
  Mixer shows when it opens. Pad inserts, Ch. Mixer or Last Used (default, as
  before).
- Settings > Ask Before Erase Pad: ERASE + pad asks before it erases a
  pad with a sample (Cancel or Do It!). Default Off.
- Settings > SAMPLE BROWSER > Fader Scrolls List: Off gives the FADER its
  FADER menu function in the browsers again (for example Pad Volume).
- Load Project and Load Kit check the free memory first. A project that
  is too big for the free memory (for example 16 tracks with about 60
  full sequences) gives the message "Not Enough Memory" and does not load,
  so the MPC does not freeze.

CHANGED FUNCTIONS

- Automate: a fade belongs to the sequence where you write it. The other
  sequences play your own volume or filter value.
- Pad colours: Step Edit Play, the Track View and the Mixer Pad page show
  the pads as the SAMPLE screen. Track Mute: green plays, red muted. While
  you select a track (SHIFT + PAD BANK, PAD BANK after an ENCODER turn,
  or the Mixer Track page with PAD FX held), the pads show the tracks and
  a pad selects that track: green, the current track bright, a muted track
  red, the ENCODER target white. PAD BANK alone still shows the bank
  colours on pads 1 to 8.
- UNMUTE ALL (SHIFT + MUTE) also unmutes all muted tracks, on every screen
  (in 0.1.5 only in Track Mute). It is one undo step: UNDO brings all the
  mutes back. In stock it had no undo. During a recording, the MPC records
  it, as before.
- Explode and Dup. Track of a track with track effects: To Submix puts the
  effects one time on a free submix, and all the tracks go to that submix.
  This uses much less CPU than one copy of the effects per track.
- Chop Mode Extract to a new track, from a pad with effects: To Track puts
  the effects one time on the new track, not on each chop pad.
- Chop Mode: Extract asks for the pad of the (first) chop. Push a pad to
  select it. The pad lights show where the chops go. The chops go on the
  pads in a row from there. When a pad in the way has a sample, Do It!
  becomes Replace. When the chops do not fit from that pad, Do It! is
  off. Track also has New Track: the chops go to a new track after the
  current track. Track can also replace the source pad with its own chop.
  K2 sets the mute group of the chop pads (at the start, the group of the
  source pad), so a chop can stop the chop before it.
- Resample Pad: K1 sets the tail, without SHIFT. The line under "Select
  pad" always shows the Knob FX print and the Pad FX print.
- Resample Pad keeps the chops of a chopped pad. The new sample has the
  same chops at the same places in the sound (also with Tune, Warp and
  Reverse). Before, the new sample had no chops.
- 16 Levels Scale: Chromatic is the first scale (K2). Each pad plays one
  semitone higher. A chord plays the same chord shape on each pad.
  After the update, K2 can show the scale before your saved scale (for
  example Major instead of Minor). Set it again.
- 16 Levels Scale Arp: with Chord on, the Arp plays the chord tones one
  at a time, as the MPC arpeggiator. One pad gives an arpeggio of its
  chord. Before, each step played the full chord.
- COPY a pad to another track: the display shows the destination track
  when you turn the ENCODER, also before you push a destination pad.
- A push of SAMPLE closes Track Mute, also when you are on the SAMPLE
  screen already.
- The Mixer, Pad View and Track View open faster.
- The TAP TEMPO light does not flash with the tempo. It stays on, a
  little dimmed.
- Settings: Knob FX List and Insert FX List are two separate lists. Hide
  an effect in one list and keep it in the other. The Insert FX List can
  also hide the 4 insert-only effects. After the update, the Insert FX List
  shows all effects: open it and set Off the effects that you hid before
  in the FX Select List.
- Settings: the Battery Monitor is removed. Its charge did not follow the
  battery. Use the stock battery light.
- Stock project: if not all pads used the Knob FX on stock, the Knob FX
  starts bypassed. Then no pad gets an effect that it did not have on
  stock. If all pads used it, it stays on.
- If SampQOL stops during SD Card Access, the computer loses the card
  before the MPC uses it again, so the two never use the card at the same
  time.
- After a crash, autorun/logs/last-exit.log on the card holds the crash
  details of the mod. Send the folder autorun/logs with a bug report.

FIXED

- Play page: SHIFT + ENCODER changes the knob that shows in the focus box:
  Keys, Pad Link or Stereo. Before, with the focus on K1, it changed Mono
  or Poly, and you did not see it.
- Resample Pad: the new sample has the Sample Tail of the pad, and the
  tail of a pad insert (for example a Reverb on the pad). Before, the new
  sample could stop at the end of the slice or of the source sample.
- Chop Mode: the chopped pad becomes Manual when you go to another track
  in Chop Mode or Extract to a new track. The Extract pads are Manual too.
  Before, the Manual change could go to the wrong pad. Then an MPC without
  the mod chopped the sample again and kept only 16 slices, also for the
  Extract pads.
- Chop Mode: K3 (Chop Type) shows the name of each type, also Regions 32,
  64 and 128. Before, Regions 32 showed "Manual" and the next positions
  showed no name.
- Chop Mode: when it opens on a pad bank without chops, it shows bank A.
  Before, the pads were dark and did nothing, for example after you
  resampled to a pad in bank H and opened Chop Mode on it.
- Chop Mode: after "CHANGE CHOP TYPE", Do It! sets the Chop Type that K3
  points to. It set the type of the first K3 step, so the result looked
  random.
- A new, empty track (the "+" in the track grid) starts without track
  effects. Before, it got a copy of the track effects of the last track.
- Explode: the new tracks get the RT Swing of the source track, in each
  sequence. They had RT Swing 0, so the groove sounded different.
- Load Kit onto a track keeps the samples of the other tracks. The other
  tracks lost all their samples.
- LOOP works on tracks 2-16: on all pads of a new track, and on the empty
  pads of an Explode track. There, LOOP did nothing, and the LOOP icon
  could show off while the sample looped. A project of an older version
  gets this fix when it loads: each pad sounds as before, and the LOOP
  icon shows if it loops.
- Track mutes (Mute Type Audio) fade out in 5 ms, without a click. This
  is for Track Mute, the Ch. Mixer, Solo and the track mutes of each
  sequence (also in Song mode). Before, the sound stopped at once, with
  a click, most of all at a sequence change.
- Recorded track mutes and pad mutes keep playing after you select
  another track (also with New Track). Before, a track change stopped
  them in all sequences until the next recording or project load. Knob
  automation (for example the filter) was not affected.
- Track Mute on the SEQ screen stays open when you push SEQ RECORD, so
  the pads record track mutes. Before, SEQ RECORD closed Track Mute and
  the pads recorded notes.
- SEQ screen: a pad press (for example to queue the next sequence) and
  PLAY do not cause an audio drop. In 0.1.5 each press stopped the audio
  for a short time, more with many tracks.
- Time signature (SHIFT + K2 on the SEQ screen): a fast turn of K2 does
  not stop the MPC. In 0.1.5 each change took about 3 seconds, and a fast
  turn stopped the MPC for some minutes.
- Export of another sequence than the current one: the stems use the
  track mutes of that sequence, and the current sequence stays the same.
  Before, a stem could be silent or missing, and the export changed the
  current sequence. A track without notes in the sequence gives no stem
  file. Before, it gave a silent file.
- Copy of a sequence (SHIFT + ERASE + pad on the SEQ screen): PLAY or
  Export after the copy does not stop the MPC, and the copy becomes the
  current sequence. Before, the MPC switched between the two sequences for
  up to 1 second, and with many tracks it could stop and restart.
- Export to a card that fails: the export stops and shows which file is
  not saved, until you push a button. Before, a write error showed a
  short "N stems" message and the missing files gave no error.
- Step Edit with the KNOB FX bar: the labels of B1-B3 show the stock
  functions that these buttons do. Before, the Pad View and Track View
  labels stayed, so SHIFT + B3 (Dupl/Expl) erased a note.
- Mixer: hold PAD FX and turn the ENCODER fast through the pads: the MPC
  keeps working. Before, the MPC could stop: the pads did not respond and
  kept the Mixer colours.
- Color Compressor on the master: its On / Off in the Mixer and Bypass on
  the COMPRESSOR screen are one setting. Before, they could show different
  states.
- Mixer: the slot list shows the right Reverb (Small, Medium or Large), the
  same as the effect page. It always showed Reverb Small.
- Pad EQ and Kill EQ: a gain knob turned fully left shows Kill. It could
  show a very low dB value, for example -385.2.
- Mute mode: the pad lights follow when you select another track. They
  showed the mutes of the track before until you left Mute mode.
- Sample Tail: the pad light goes back to normal when the tail stops. The
  pad stayed bright until you changed the screen.
- Tail page: ERASE + K1 or K2 erases the Tail automation of the pad. Before,
  ERASE + knob did nothing there, so you could not erase it.
- Project safety net: when the internal storage has less than 512 MB free,
  it gives back the space of erased samples. Long samples could fill the
  storage, and stock then showed "Insufficient space on drive".
- Explode and New Track, then Undo and Redo: the new tracks keep their own
  colour, and Explode pads stay on Out Track. Before, the new tracks got
  the colour of the source track, and the pads went back to Out Master.
- Explode of a track with a Mute Group, then Undo and Redo: the track of
  the Mute Group keeps its automation. Before, the Redo erased the
  automation of that track in the sequence.

FIXED (STOCK PROBLEMS)

- Song Export to a sequence keeps the RT Swing. Each track of the new
  sequence gets the RT Swing of its sequence in the first song part.
  Before, the new sequence played without swing.
- Time Correct keeps all notes that you play at the same time in 16 Levels
  (also the chords of Scale and KEYS). Stock kept only one of them.
- Song mode shows the tempo that plays. With BPM: GBL, each row shows the
  global tempo. Stock showed the tempo of the sequence.
- A long sample uses less internal storage after an edit (for example
  Normalize) or at the end of Chop Mode. Stock kept an old copy until the
  next save or load.
- Normalize, Trim, Extract and Resample give each version its own sample
  file. After Undo and a restart, no "Sample not found". Stock used a file
  name again, and Undo deleted a file that an older version still used.
- Resample onto a pad with a sample: no "Sample not found" two restarts
  later. Stock deleted the replaced sample at the start, but kept it in
  the project.
- SD Card Access works with a card named "MPC SAMPLE" (the name the MPC
  gives a card when it formats it). Stock did not disconnect such a card
  from the MPC, so the MPC and the computer used it at the same time.
  This can damage the files on the card. If the card is busy, a message
  tells you not to copy files.
- Eject of the SD card in the browser: after you put the card in again,
  your Home Folder and Export folder on the card work. Stock often made
  empty folders where the card was, so the card got a new path and files
  could go to memory instead of the card.

KNOWN ISSUES

- When the MPC plays and you change the sequence (also in Song mode), you
  can hear a short gap. This occurs more with many tracks or effects.
- A pad with Out set to a submix or an output still stops at once (with
  a click) when its track gets an Audio Mute.
- Automate: after you make a sequence with a fade longer, a change of your
  own volume or filter value in another sequence can go back to the old
  value after the next start. This occurs when the project saves while
  the sequence with the fade is selected. Set the value again.
- Without SampQOL, a track with its own MIDI channel sends the 16 Levels
  source note, not the real note. A track with MIDI Off sends as MIDI
  Config sets.
- Without SampQOL, a pad mute always sounds as Mute Type Audio.
- Without SampQOL, a pad with Stereo plays both channels.
- Without SampQOL, the track mutes of each sequence do not play (also
  after Song Export). All tracks sound.
- "Insufficient space on drive" is about the internal storage, not the SD
  card. The internal storage always keeps about 400 MB free. A sample that
  you load from the SD card is copied to the internal storage, and
  Normalize makes a second, larger copy. Save your projects and samples on
  the SD card. Keep the internal storage as stock as possible.


Version 0.1.5 (1 November 2026)
-------------------------------

HIGHLIGHTS

- Track mutes per sequence, as on the MPC Live/One/X etc.
- Hold PAD BANK and push - or +: the current track moves up or down in the track order.
- Note Repeat in Pad View (Step Edit) and Track View.
- Pad View: cut notes and paste them in another place.
- Sample Select: pads that have a sample can play their own sound next to
  the preview (Own Sample).
- Resample Pad can also print the Pad FX (On / Off).

SEQUENCES AND TRACKS

- Track mutes per sequence, as on the MPC Live: each sequence keeps its own
  track mutes. A song that you export to a sequence keeps the track mutes
  of each part.
- Hold PAD BANK and push - or +: the current track moves one place up or
  down. One UNDO moves it back. This works on all screens.

STEP EDIT

- Note Repeat works in Step Edit: in the Pad View (also with Steps on) and
  in the Track View.
- Step Edit: cut notes and paste them in another place. Pad View: Cut
  (SHIFT + B1). Track View: Copy the notes, then ERASE them.

MIXER AND EFFECTS

- Ch. Mixer: Mute on a track strip and Track Mute are one mute. The strip
  shows Mute also when the sequence plays a recorded track mute.
- Pad FX: Fixed effects stay on when you leave the Pad FX screen, as Latch.
- SHIFT + PAD FX can open the stock Pad FX screen at once (Settings >
  Shortcuts). The default is Flex Beat, as stock.
- FX Select and the Insert FX list show an icon for each effect group.

KNOBS

- Sample Tail and 16 Levels Scale: the encoder changes the value of the last
  knob that you turned, as on the EQ page.

SAMPLE RECORD AND RESAMPLE

- Resample Pad: also prints the Pad FX that are on (Fixed or Latch). You set
  the Pad FX print and the Knob FX print On or Off. SHIFT + K1 sets the tail
  (0 to 10 seconds) when an effect is in the new sample.

LOADING AND SAVING

- Sample Select: a pad press selects the pad and previews the file at
  once. SHIFT + K2 "Own Sample": pads with a sample play their own sound, so
  you can compare files with your kit. B3 is the stock auto-preview.
- Sample Select: New Folder also works in an empty folder.
- Browsers: the FADER scrolls the list, as a scrollbar.

FIXED

- Load Kit and Load Project: two drum tracks with the same name lost notes
  when you saved. Each track gets its own name (for example "Drum 001-2")
  and keeps its notes.
- Load Kit, then UNDO: the next save could crash when two tracks had the
  name of the kit.
- Half Seq and Double Seq (SHIFT + PAD 2 / 3) change all drum tracks. They
  changed only track 1.
- Track Mute: the pad of a muted track is light red. It was off, as a pad
  without a track.
- Pad EQ: a kill also stops the attack of a new note. The first part of a
  snare or a clap went through the kill.
- MAIN VOLUME works in the Pad View and the Track View. It did nothing
  there, or it changed the steps.
- Step Edit keeps the cursor, the selection and the copied notes when you
  open a stock screen (for example Resample or the FADER menu) and go back.
  The Pad View opened again at step 1.
- Track View: Paste after Copy and ERASE puts the notes back in the same
  place. Paste did nothing there.
- Track View: Copy and Duplicate take up to 8192 notes. With more than 512
  notes, they copied only a part. With more than 8192 notes, the MPC shows
  "Too many notes".
- The folder pages (Home Folder, Save Sample, Save Project, Export) go up
  to the root of the SD card, as Sample Select. They stopped in the folder
  MPC-Sample.
- Sample Select: a push on the selected pad on a folder does not open
  New Folder.
- Sample Select: Prev. Vol. does not cover a long folder name, and does
  not show on a folder.
- Sample Select: New Folder (B3) shows as a stock button, not as the
  Preview box.

KNOWN ISSUES

- Battery Monitor: the charge is an estimate from a voltage. It can stay at
  one value (for example 45%) and not follow the battery. The stock battery
  light shows the correct state.
- A stock MPC Sample does not play the track mutes in a sequence that you
  made with Song Export. All tracks sound there.
- "Insufficient space on drive" is about the internal storage, not the SD
  card. The internal storage always keeps about 400 MB free. Save your
  projects and samples on the SD card. Keep the internal storage as stock
  as possible.
- Time signature (SHIFT + K2 on the SEQ screen): each change takes about
  3 seconds. When you turn K2 fast, the changes add up and the MPC stops
  for some minutes. Do not turn off the MPC: it comes back by itself. Turn
  K2 one step and wait. We are working on a fix.
- When the MPC plays and you change the sequence (also in Song mode), you
  can hear a short gap or click. This occurs more with many tracks or
  effects. We are working on a fix.

Version 0.1.4.9 (31 October 2026)
---------------------------------

START-UP AND SAFETY

- With the SD card in, SampQOL starts by itself at start-up, without a
  question. Without the SD card, the MPC starts as stock 1.3.0.
- Stock with the SD card in: rename the folder "autorun" (for example to
  "autorun-off"), or move it off the top level of the card. See the MANUAL,
  Troubleshooting.

FIXED

- FULL LEVEL (SHIFT + PAD 1) works in the Pad View and the Track View: each
  new note from a pad has full velocity.


Version 0.1.4.8 (31 October 2026)
---------------------------------

SEQUENCES AND TRACKS

- Explode: a pad with Out Master goes to Out Track on its new track, so
  the track strip meters, mutes and sets its volume.

MIXER AND EFFECTS

- Mixer: B1 shows the submix that the current pad (or its track) goes to.

FIXED

- The SD card works with each card name. In 0.1.4.7 a card with a name
  other than "MPC" (for example "MPC SAMPLE", the name the MPC gives when it
  formats a card) showed "No SD card" on the folder pages, saved projects
  and exports on Internal, and did not keep the Settings.
- Mixer: the Ch. Mixer and Pad Mixer screens do not flicker during
  playback.


Version 0.1.4.7 (30 October 2026)
---------------------------------

HIGHLIGHTS

- Up to 16 drum tracks in a project.
- Step Edit: a Pad View with a step sequencer, and a Track View with one
  row for each track.
- Mixer: inserts on pads, tracks, 8 submixes and the master.
- Pad EQ: a 3-band kill EQ for each pad, with a live spectrum.
- Chop Mode: up to 128 slices, and Extract to pads without a new WAV.
- Record pad mutes and track mutes.
- A MIDI keyboard plays the selected pad chromatically.
- Sample Select: make a new folder on the SD card.
- An Undo counter, and Undo on SAMPLE RECORD.
- Sample Record: To Seq puts the take in the sequence, and a Looper records
  more passes.
- Export: a mixdown and stems of a sequence as WAV.

BUTTONS THAT WORK DIFFERENTLY

- SHIFT + SAMPLE opens the Pad View (Step Edit). Stock: Input Config.
- PAD FX opens the Mixer. Stock: Pad FX.
- Settings > Shortcuts gives back the stock screens.
- Select the track: hold PAD BANK and turn the encoder, or push
  SHIFT + PAD BANK + a pad (1-16).
- Chop Mode: Extract makes no new WAV. Stock: a new WAV for each chop.

START-UP AND SAFETY

- At start-up, the MPC asks "Start SampQOL OS?". B1 = Start.
  B3 = Cancel = stock 1.3.0.
- A start-up screen shows the logo and the version. Ready in about 17 s.
- A watchdog starts the mod again after a crash. Two crashes = stock.
- On a firmware other than 1.3.0, the MPC starts as stock.
- Crash logs go to the SD card.
- A safety net keeps the samples that stock deletes at load. If stock
  changed the project, the MPC asks to load or delete the recovery copy.
- The browsers do not show the "autorun" folder of the mod.
- SD Card Access works with the mod.

SETTINGS

- A new Settings screen, next to MIDI Config, with all mod options.
- Start drive for samples and for projects, CPU/RAM monitor and battery
  monitor.
- Home Folder: Sample Select always opens in a folder that you choose.
- Show Knob Values, screen brightness and pad brightness.
- Shortcuts: pick the screen of SHIFT + pad, SHIFT + SAMPLE and PAD FX.
- Hide the triplet grids.
- Count-In at Start: Count-In is on when the MPC starts (default). Set it
  to Off to start without Count-In.

KNOBS

- All knobs on the mod screens follow Parameter Takeover, as stock knobs.

SAMPLE MODE

- Pad EQ: a 3-band kill EQ for each pad, with a live spectrum.
- Sample Tail: the end of a sample fades out, so a chop does not stop
  abruptly.
- 16 Levels Scale: the pads play a scale, a chord or an arpeggio.
- Keys: a MIDI keyboard plays the selected pad chromatically.
- A chord on one pad (Keys, 16 Levels Scale): each tone plays with its own
  length.
- The SAMPLE screen shows the sequence, the track and the pad.
- Chop Mode: up to 128 slices.
- Chop Mode: Chop Type Threshold and Split make up to 64 slices.
- Chop Mode: Chop Type Regions also gives 32 and 64 regions.
- Chop Mode: Link Slices for each pad, and a question before a rechop.
- Chop Mode: an option (Settings) to snap to a zero crossing at every zoom
  level.
- Chop Mode: Extract a chop to a pad, without a new WAV.
- Chop Mode: when you leave Chop Mode, a Threshold or Regions chop becomes
  Manual. The slices stay, also on an MPC without the mod.

SAMPLE RECORD

- To Seq: the recording goes in the sequence as a note.
- Looper: record more than one pass in one loop.
- Undo and Redo work on SAMPLE RECORD. A take is one undo step.
- STOP stays on SAMPLE RECORD.
- The Input Config settings are on SAMPLE RECORD.

SEQUENCES AND TRACKS

- Up to 16 drum tracks. Each track has its own 8 banks.
- Select a track, or make a new track.
- Copy a pad to another track.
- Select a sequence from any screen. It changes at the end of the loop.
- While you hold SEQ, the pads show the sequences (green, yellow, red), also
  on the Flex Beat and Pad FX screens.
- The SAMPLE screen shows the next sequence until the end of the loop.
- Select grid: a 4x4 grid shows the tracks or sequences while you select.
  A new track shows as "+".
- Rename a sequence, with ready-made names.
- SEQ mode: only sequences with events light up.
- Mutes: record pad mutes and track mutes.
- After Explode or Delete, a track named "Track n" gets the number of its
  new place. Names that you gave stay.

STEP EDIT

- Pad View: pads on the rows, 1 to 8 bars.
- Pad View: the selected pad lights up brighter on the pads.
- Track View: all drum tracks on the rows, 1 to 8 bars.
- Steps: the 16 pads are 16 steps, as on a step sequencer.
- Steps: 1 bar in 1/16 by default. Zoom from 1/64 to 16 bars without a
  change to your Time Correct.
- Pad View and Track View show the end of the sequence.
- Select notes, then move them, and set the length and the velocity.
- Copy, Paste, Duplicate and Clear, also into another sequence.
- Track View: Automate writes a volume or filter fade in the selection.
- Explode: each pad gets its own track.
- Track View: delete a track, with its notes in all sequences.
- View Follow: the Pad View and the Track View follow the playhead or the
  cursor.
- Play the selection in a loop.
- Finer grids: 1/64 and 1/64T.
- Pad View: zoom the view to 1, 2, 4 or 8 bars, as in the Track View.

MIXER AND EFFECTS

- PAD FX opens the Mixer, from every mode.
- Mixer: Pad, Track, Submix (1-8) and Master, with 4 inserts each.
- Ch. Mixer and Pad Mixer: 8 strips per page with meters, Mute and Solo.
  Turn the encoder for more strips.
- Ch. Mixer and Pad Mixer: K2 = pan. The FADER and the encoder set the
  volume of the selected strip.
- Ch. Mixer and Pad Mixer: SHIFT + B1 opens the inserts of the selected strip.
- FADER menu: Track Volume (stock: Kit Volume) sets the volume of the
  current track, as K1 on the Ch. Mixer. REC + PLAY records it.
- Rename a pad, track or submix, and give it a colour.
- Remove or hide the fixed master effects. A hidden effect keeps working
  and frees its slot. On another MPC it does not play.
- Undo works in the Mixer. REC + PLAY records on/off and volume.
- Knob FX is on the master: all pads play through it.
- Color Comp. on a track or submix.
- Pad FX: Fixed holds the effect after a tap. The FADER sets the depth.
- FX Select List: show only the effects that you use.
- Effect page: LP, HP and BP Filter show a filter curve with the cutoff and
  a live spectrum of the sound.
- Effect page: the Limiter shows meters for input, gain reduction and output.
- Effect page: on a track or a submix, the knobs of each effect record
  automation.
- Kill EQ as an insert on a track, a submix or the master: the 3-band kill
  EQ of the pad, with the same page and live spectrum. On a track or a
  submix, the knobs record automation.
- Mixer: select a pad, track or submix with PAD FX and the encoder.

UNDO AND REDO

- The Undo popup shows a counter and tells what changed.

ERASING

- ERASE AUTOMATION: erase all automation of a pad at once.
- ERASE + FADER (Track Volume): erase the volume automation of the current
  track in this sequence.

LOADING AND SAVING

- Sample Select: Preview with its own volume. The selected pad also
  previews the file.
- Sample Select: make a new folder on the SD card.
- Save Sample and Save Project: choose the folder. The MPC remembers the
  last folder.
- Save Project asks before it replaces a project with the same name.
- Browsers: jump 10 rows, and remember your place in each folder.
- Save Project: a random name.
- New Project from a template.
- Export: a mixdown and stems of a sequence (WAV 24-bit 44.1 kHz). The file
  names have the project name, and the tempo if you select it.
- Resample Pad: resample one pad with its tail, also with the Knob FX.

FIXED (STOCK PROBLEMS)

- 16 Levels: hold pad 1, push pad 2, release pad 1: pad 2 stopped too.

KNOWN ISSUES

- A stock MPC Sample loads only the first drum track of a SampQOL project.
  Recorded pad mutes and the Track Volume do not play there.
- Without SampQOL, the Pad EQ and a Hidden master effect do not play, and
  the Kill EQ insert plays as a PEQ 2-Band, 2-Shelf (no kill).
- Without SampQOL, a chord on one pad in Note On mode stops at the
  shortest note.
- The Knob FX is global: it is on the master, and all pads play through
  it. You cannot select pads for the Knob FX one by one, as in stock
  (FX Select).
