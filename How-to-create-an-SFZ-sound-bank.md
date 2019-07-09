As our archive of samples grows, it's easier and faster if we could automate some tasks. For example, automatically update all sound bank formats when a small fix is made in one sample. It is also more easy to maintain combined sounds sets (like the General MIDI set) if their sources can be automatically processed.

[FreePats' tools](https://github.com/zenvoid/SF-Tools) are not yet completed, but they can be used already to convert SFZ sound banks to other formats. There is an experimental version in the works, which will further expand the automation and handling of sound banks.

This document provides some information to create sound banks in the preferred _source_ format. If you want to contribute something in other format, please don't let these instructions block you, they are not mandatory. Someone can later extract and create a SFZ with your samples.

## Basic structure

The SFZ format consists of a text file that describes the instrument, along with a series of samples that contain the sounds. Most FreePats' sound banks use the folowing structure:

```
NameOfTheSoundBank-YYYYMMDD.sfz
samples/
```

It may also contain other files, and possibly photos of the actual instrument recorded.

The _samples_ directory contains all samples in WAV format. The name of those files can be anything. It would be useful if all our sound banks use the same naming convention, but there is no such naming convention yet. If the instrument has been sampled in chromatic notes, it is recommended that its name contains the pitch in either MIDI numbers or musical note names (C#4, D5...).

[A4 should be tuned to 440Hz](https://en.wikipedia.org/wiki/A440_(pitch_standard)). C4 is middle C, which corresponds to MIDI pitch number 60.

## Examples

### Basic

```
//+ Name: Glass harmonica
//+ Date: 2019-07-05

<global>
 ampeg_release=0.8
 loop_mode=loop_continuous

<group>
<region>
 lokey=36 hikey=40
 pitch_keycenter=38
 loop_start=244730 loop_end=333808
 sample=samples/D2.wav
<region>
 lokey=41 hikey=45
 pitch_keycenter=43
 loop_start=335793 loop_end=486976
 sample=samples/G2.wav
```

Lines starting with **//+** are special instructions that will help our software to automatically process and convert the sound bank to other formats. Lines starting with **//** (including **//+**) are just comments, and they will be ignored by other SFZ programs.

If the instrument does not contain loops, the instructions *loop_mode*, *loop_start* and *loop_end* should be removed.

A complete instrument will usually have many more _regions_, one for each sample.

### Velocity layers

```
//+ Name: Baroque guitar
//+ Date: 2019-07-09

<global>
 ampeg_release=0.9

<group>
 lovel=0 hivel=80
<region>
 lokey=36 hikey=40
 pitch_keycenter=38
 sample=samples/D2v1.wav
<region>
 lokey=41 hikey=45
 pitch_keycenter=43
 sample=samples/G2v1.wav

<group>
 lovel=81 hivel=127
<region>
 lokey=36 hikey=40
 pitch_keycenter=38
 sample=samples/D2v2.wav
<region>
 lokey=41 hikey=45
 pitch_keycenter=43
 sample=samples/G2v2.wav
```

### Randomized and round-robin samples

```
//+ Name: Chromatic drums
//+ Date: 2019-07-09

<global>
 ampeg_release=1.5

<group>
 //+ RandomRegion: Yes
 lokey=36 hikey=40
 pitch_keycenter=38
 seq_length=2
<region>
 seq_position=1
 sample=samples/D2_01.wav
<region>
 seq_position=2
 sample=samples/D2_02.wav

<group>
 //+ RandomRegion: Yes
 lokey=41 hikey=45
 pitch_keycenter=43
 seq_length=3
<region>
 seq_position=1
 sample=samples/G2_01.wav
<region>
 seq_position=2
 sample=samples/G2_02.wav
<region>
 seq_position=3
 sample=samples/G2_03.wav
```

When the special instruction **//+ RandomRegion: Yes** is placed inside a group, it means that its following _regions_ are meant to be played in random or sequential (round-robin) way, but only one should be chosen each time. It can be achieved within SFZ sound banks by using *seq_length* / *seq_position* for sequential selection, or *lorand* / *hirand* for random selection.

When converting the sound bank to other formats like the SF2, which don't support those features, FreePats' tools will try to simulate a slight randomness by creating many velocity layers with a different sample on each one.

## Advanced features

**To do**
