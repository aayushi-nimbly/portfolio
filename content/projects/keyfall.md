---
title: Keyfall
description: >-
  A browser piano you play with your computer keyboard, touch or a MIDI
  keyboard, with songs from several online sources. I added 120 instruments,
  smarter pasted-note reading, saved songs and a resizable keyboard.
tags: [TypeScript, Vite, Tone.js, Web Audio, Web MIDI, PWA]
github: https://github.com/aayushi-nimbly/keyfall
demo: https://shanki200801.github.io/keyfall/
date: 2026-12
---

## What it is

Keyfall is a piano in the browser. Notes fall towards the keys like a rhythm game, and you can
play with your computer keyboard, mouse, touch or a connected MIDI keyboard. Songs can be found by
searching BitMidi, The Session and the Internet Archive at once, or loaded from a MIDI, MusicXML or
ABC file. There are three ways to play a song: Demo plays it for you, Play Along scores the notes
you hit on time, and Practice waits for you to play each note.

The app was started by [Shashank](https://github.com/Shanki200801/keyfall). I contributed the
features below as pull requests, all merged into the original project.

## What I built

- **120 instruments with a searchable picker.** Pianos, bells, organs, guitars, strings, brass,
  synths, world instruments and percussion, grouped by family. Search by name or family, such as
  `sax` or `synth pad`, and your choice is remembered.
- **Pasted notes in the formats people actually use.** Note names without octaves (`E D# E B`),
  lowercase notes, solfège (`Do Re Mi`), dashes, arrows and bar lines between notes, and words
  mixed in (`Twinkle: C C G G`). Text that isn't music shows a clear error instead of playing
  random notes.
- **My songs.** Give an import a name and it's saved, with rename and delete, and it shows up in
  search. Names must be unique, ignoring case and extra spaces.
- **Resizable keyboard.** On desktop, drag the line above the keys to make the keyboard taller or
  shorter, or use the arrow keys for the same thing.

## How it works

### Guessing the octave

When someone pastes `E D# E B D C A` there's no octave to go on. Each note is placed in the octave
closest to the note before it, so steps and small leaps keep the melody's shape. On its own that
drifts: a repeated rising arpeggio climbs an octave every time round. So each choice also pays a
small cost for being far from the middle of the keyboard, which pulls the melody back without
flattening real leaps.

Lowercase letters are only read as notes when every token in the text is a note, so a letter sheet
like `t e a` (where letters stand for keys) isn't mistaken for the notes E and A.

### Instruments that fail cleanly

Samples come from public soundfonts and load the first time you pick an instrument. The old
instrument keeps playing until the new one is ready, with a spinner meanwhile. If any sample file
fails, the load is retried once, since a single flaky request shouldn't lose an instrument. If it
fails again, the instrument is hidden from the picker for the session and the previous one stays on,
rather than quietly switching you to a synth sound.

There are no free ukulele samples, so the ukulele is the nylon guitar with the low body resonance
filtered out and a shorter release.

## Stack

TypeScript and Vite with no framework. Tone.js plays the samples, `@tonejs/midi` reads MIDI files,
abcjs handles ABC notation and fflate unzips compressed MusicXML. It deploys to GitHub Pages and can
be installed as an app on a phone.
