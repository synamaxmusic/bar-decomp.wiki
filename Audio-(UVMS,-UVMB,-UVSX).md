# UVMS, UVMB, UVSX

There are three different FORM filetypes that are related to audio, **UVMS** (music sequences), **UVMB** (music bank), and **UVSX** (sound effects bank).

In Pilotwings, there are no UVMS or UVMB files.  This means PW64's music sequences are stored without a FORM header, which makes it slightly more difficult to immediately identify the data.

UVMB and UVSX files are structured exactly the same way and are just containers for common N64 **.CTL** and **.TBL** sound bank formats.  .CTL contains all the sound effects parameters like panning, reverb, volume, pitch, etc., while .TBL contains all the ADPCM-compressed sound data stored as one big wavetable.

Inside the UVMS file, there is another file system tag called **SEQS** that is followed by a table of contents which lists every relative address for each song and their length in bytes.  The music sequence data itself is very close to regular MIDI commands.

## UVMS File Structure

Offset |  Length  | Description           
-------|----------|-----------------------
0x0000 | 0x4      | "`SEQS`" header
0x0004 | 0x4      | Size of `SEQS` chunk (this does not include the header and size bytes)
0x0008 | 0x2      | "`S1`" header
0x000A | 0x2      | Total amount of sequences (`0x10` for BAR)
0x000C | 0x4      | Relative address of first sequence (this size is also offset at 0x0008)
0x0010 | 0x4      | Size of first sequence
...    | ...      | Address/size entries for each sequence afterwards

## Music Sequence File Structure

Offset |  Length  | Description           
-------|----------|-----------------------
0x0000 | 0x4      |`00 00 00 44` (header size)

