# UVMS, UVMB, UVSX

There are three different FORM filetypes that are related to audio, **UVMS** (music sequences), **UVMB** (music bank), and **UVSX** (sound effects bank).

In Pilotwings 64, there are no UVMS or UVMB files.  This means PW64's music sequences are stored without a FORM header, which makes it slightly more difficult to immediately identify the data.

UVMB and UVSX files are structured exactly the same way and are just containers for common N64 **.CTL** and **.TBL** sound bank formats.  .CTL contains all the sound effects parameters like panning, reverb, volume, pitch, etc., while .TBL contains all the ADPCM-compressed sound data stored as one big wavetable.

Inside the UVMS file, there is another file system tag called **SEQS** that is followed by a table of contents which lists every relative address for each song sequence and their length in bytes.  Luke with UVMS and UVMB, the SEQS header is not used in PW64; however, another header labeled as **S1** can be found in PW64, BAR, F-1 World Grand Prix, and presumably other PEI games like F-1 World Grand Prix II and Aero Fighters Assault.

The music sequence data itself appears to match up with the Compressed MIDI File format described in the N64 Programming Manual (https://ultra64.ca/files/documentation/online-manuals/man/pro-man/pro19/index19.4.html).  It's very close to regular MIDI commands though there are differences that are listed below.

## UVMS File Structure

Offset |  Length  | Description           
-------|----------|-----------------------
0x0000 | 0x4      | "`SEQS`" header
0x0004 | 0x4      | Size of `SEQS` chunk (this does not include the header and size bytes)
0x0008 | 0x2      | "`S1`" header (starting offset for file lengths)
0x000A | 0x2      | Total amount of sequences (`0x10` for BAR)
0x000C | 0x4      | Relative address of first sequence (this size is also offset at 0x0008)
0x0010 | 0x4      | Size of first sequence
...    | ...      | Address/size entries for each sequence afterwards

## Music Sequence File Structure (*.CMF - Compressed MIDI File)

Each music sequence starts off with a header that contains 16 track offsets and the time division value.  In BAR, only MIDI tracks 1 and 10 are used.  Track 10 is a percussion-only track that's used for drums and other percussive instruments.

Offset |  Length  | Description           
-------|----------|-----------------------
0x0000 | 0x04     | `00 00 00 44` (First MIDI channel offset)
0x0004 | 0x3C     | Additional track offsets (if no track exists, then it's zero)
0x0040 | 0x04     | `00 00 00 78` (120 ticks per quarter note)

## MIDI Events

The following data was taken from the Main Menu music sequence (located at 0xCEF046).  

Again, the file structure is very similar to MIDI.  A variable delta-time value is followed by an event byte that can be further expanded upon with additional bytes.  See this link for more info on how MIDI works: https://midimusic.github.io/tech/midispec.html

It appears that running status is used; this means that if the next MIDI event is the same as the previous one, then the status byte can be omitted.

Offset |  Length  | Description           
-------|----------|-----------------------
0x0044 | 0x6      | `00 FF 51 xx xx xx` (Zero delta-time, "Set Tempo" Meta-Event)
0x004A | 0x5      | `00 FF 2E 00 FF` (loop start marker)
0x004F | 0x3      | `00 Cx yy`(Zero delta-time, Change Instrument - Midi Channel x, Instrument y)
0x0052 | 0x4      | `00 90 3C 64` (Zero delta-time, Channel 0 Note On, Note 3C, Velocity 64)
0x0056 | 0x2      | `83 5F` There are no note offs, instead note ons are followed by a variable length number that specifies the number of ticks duration. As an example, a note on of middle C with a velocity of 80 and a duration of 240 ticks would be expressed by the following sequence of hex bytes: 0x90 0x3C 0x50 0x81 0x70. Note that when calculating the deltas between events, the duration is not taken into account. 
0x0058 | 0x4      | `83 60 3C 64` (Delta-time, Note On but no `0x90` status byte due to running status, Note 3C, Velocity 64)
0x005C | 0x2      | `83 5F` (delta time for note duration)
0x005E | 0x2      | `83 60` (delta time for next note on)
0x0060 | 0x4      | `FE 00 0C 0C` (repeating meta-event - `0C 0C` = length/count?)

## Differences with Standard MIDI

As mentioned previously, there are several differences with the sequence data that differs from Standard MIDI.  

* The set tempo MIDI meta event (`FF 51 03`) has been truncated to (`FF 51`) since it's assumed that the tempo value is always 3 bytes in length.
* `FE` is listed as "active sense" for Standard MIDI, but here it's used instead for repeating previous MIDI events.

## Tools

* SBC - https://github.com/matthewcpp/sbc (This can be used to compile all the music sequences together and generate a table of contents for SEQS)