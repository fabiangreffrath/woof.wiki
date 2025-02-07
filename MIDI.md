## Native MIDI Implementation

Woof! provides native MIDI support via WinMM for Windows, ALSA for Linux, and Core MIDI for macOS.

### Configuration File

The following native MIDI options are located in `woof.cfg`. The default values are recommended for most users.

| Name | Default | Min | Max | Description |
| --- | --- | --- | --- | -- |
| midi_complevel | 1 | 0 | 2 | Compatibility level (0 = Vanilla; 1 = Standard; 2 = Full). "Vanilla" emulates Doom's DMX driver. "Standard" emulates Microsoft GS Wavetable Synth. "Full" sends all MIDI messages. |
| midi_reset_type | 1 | 0 | 3 | Reset type (0 = No SysEx; 1 = GM; 2 = GS; 3 = XG). "No SysEx" is a partial reset for devices that don't support SysEx messages. |
| midi_reset_delay | -1 | -1 | 2000 | Delay after reset (-1 = Auto; 0 = None; 1-2000 = Milliseconds). Hardware devices require time to execute a reset. If the first few notes of a song are cut off, try increasing this value. |
| midi_ctf | 1 | 0 | 1 | Fix invalid instruments by emulating SC-55 capital tone fallback (CTF). This may help with missing notes, pianos sounds, or silence caused by incorrectly written songs.
| midi_sysex_volume | 0 | 0 | 1 | Use SysEx messages to control volume. Useful for real or emulated hardware MIDI devices when making adjustments to the above options. |
| midi_gain | 0 | -20 | 0 | Gain [dB] adjustment for native MIDI only. Does not affect other music types. |

### Legend

| Symbol | Meaning |
| --- | --- |
| :heavy_check_mark: | Supported |
| :warning: | Conditionally supported, see notes | 
| :x: | Not supported |

### Channel and System Messages

| Status Byte | MIDI Message | Vanilla | Standard | Full |
| --- | --- | --- | --- | --- |
| 0x8n | Note Off | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |
| 0x9n | Note On | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |
| 0xAn | Polyphonic Key Pressure (Aftertouch) | :x: | :x: | :heavy_check_mark: |
| 0xBn | Control Change (Controller) | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |
| 0xCn | Program Change | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |
| 0xDn | Channel Pressure (Channel Aftertouch) | :x: | :x: | :heavy_check_mark: |
| 0xEn | Pitch Bend | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |
| 0xF0 | SysEx SOX | :x: | :x: | :heavy_check_mark: |
| 0xF7 | SysEx EOX | :x: | :x: | :heavy_check_mark: |
| 0xFF | Meta Message | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |

### Meta Messages
| Meta Type | Function | Vanilla | Standard | Full |
| --- | --- | --- | --- | --- |
| 0x06 | Marker (Final Fantasy: loopStart, loopEnd) | :x: | :heavy_check_mark: | :heavy_check_mark: |
| 0x2F | End of Track | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |
| 0x51 | Set Tempo | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |

### Registered Parameter Numbers

| RPN MSB | RPN LSB | Function | Vanilla | Standard | Full |
| --- | --- | --- | --- | --- | --- |
| 0x00 | 0x00 | Pitch Bend Sensitivity | :x: | :heavy_check_mark: | :heavy_check_mark: |
| 0x00 | 0x01 | Channel Fine Tuning | :x: | :heavy_check_mark: | :heavy_check_mark: |
| 0x00 | 0x02 | Channel Coarse Tuning  | :x: | :heavy_check_mark: | :heavy_check_mark: |
| 0x00 | 0x03 | Tuning Program Select | :x: | :x: | :heavy_check_mark: |
| 0x00 | 0x04 | Tuning Bank Select | :x: | :x: | :heavy_check_mark: |
| 0x00 | 0x05 | Modulation Depth Range | :x: | :x: | :heavy_check_mark: |
| 0x7F | 0x7F | RPN NULL | :x: | :heavy_check_mark: | :heavy_check_mark: |

### Controllers

| CC\# | Hex | Function | Vanilla | Standard | Full |
| --- | --- | --- | --- | --- | --- |
| 0 | 0x00 | Bank Select (MSB) | :x: | :heavy_check_mark: | :heavy_check_mark: |
| 1 | 0x01 | Modulation Wheel (MSB) | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |
| 2 | 0x02 | Breath Controller (MSB) | :x: | :x: | :heavy_check_mark: |
| 4 | 0x04 | Foot Controller (MSB) | :x: | :x: | :heavy_check_mark: |
| 5 | 0x05 | Portamento Time (MSB) | :x: | :x: | :heavy_check_mark: |
| 6 | 0x06 | Data Entry (MSB) | :x: | :heavy_check_mark: | :heavy_check_mark: |
| 7 | 0x07 | Channel Volume (MSB) | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |
| 8 | 0x08 | Balance (MSB) | :x: | :x: | :heavy_check_mark: |
| 10 | 0x0A | Pan (MSB) | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |
| 11 | 0x0B | Expression (MSB) | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |
| 12 | 0x0C | Effect Control 1 (MSB) | :x: | :x: | :heavy_check_mark: |
| 13 | 0x0D | Effect Control 2 (MSB) | :x: | :x: | :heavy_check_mark: |
| 16 | 0x10 | General Purpose Controller 1 (MSB) | :x: | :x: | :heavy_check_mark: |
| 17 | 0x11 | General Purpose Controller 2 (MSB) | :x: | :x: | :heavy_check_mark: |
| 18 | 0x12 | General Purpose Controller 3 (MSB) | :x: | :x: | :heavy_check_mark: |
| 19 | 0x13 | General Purpose Controller 4 (MSB) | :x: | :x: | :heavy_check_mark: |
| 32 | 0x20 | Bank Select (LSB) | :x: | :heavy_check_mark: | :heavy_check_mark: |
| 33 | 0x21 | Modulation Wheel (LSB) | :x: | :x: | :heavy_check_mark: |
| 34 | 0x22 | Breath Controller (LSB) | :x: | :x: | :heavy_check_mark: |
| 36 | 0x24 | Foot Controller (LSB) | :x: | :x: | :heavy_check_mark: |
| 37 | 0x25 | Portamento Time (LSB) | :x: | :x: | :heavy_check_mark: |
| 38 | 0x26 | Data Entry (LSB) | :x: | :heavy_check_mark: | :heavy_check_mark: |
| 39 | 0x27 | Channel Volume (LSB) | :x: | :x: | :x: |
| 40 | 0x28 | Balance (LSB) | :x: | :x: | :heavy_check_mark: |
| 42 | 0x2A | Pan (LSB) | :x: | :x: | :heavy_check_mark: |
| 43 | 0x2B | Expression (LSB) | :x: | :x: | :heavy_check_mark: |
| 44 | 0x2C | Effect Control 1 (LSB) | :x: | :x: | :heavy_check_mark: |
| 45 | 0x2D | Effect Control 2 (LSB) | :x: | :x: | :heavy_check_mark: |
| 48 | 0x30 | General Purpose Controller 1 (LSB) | :x: | :x: | :heavy_check_mark: |
| 49 | 0x31 | General Purpose Controller 2 (LSB) | :x: | :x: | :heavy_check_mark: |
| 50 | 0x32 | General Purpose Controller 3 (LSB) | :x: | :x: | :heavy_check_mark: |
| 51 | 0x33 | General Purpose Controller 4 (LSB) | :x: | :x: | :heavy_check_mark: |
| 64 | 0x40 | Sustain Pedal (Damper, Hold 1) | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |
| 65 | 0x41 | Portamento On/Off | :x: | :x: | :heavy_check_mark: |
| 66 | 0x42 | Sostenuto | :x: | :x: | :heavy_check_mark: |
| 67 | 0x43 | Soft Pedal | :heavy_check_mark: | :warning:\[1\]| :heavy_check_mark: |
| 68 | 0x44 | Legato Footswitch | :x: | :x: | :heavy_check_mark: |
| 69 | 0x45 | Hold 2 | :x: | :x: | :heavy_check_mark: |
| 70 | 0x46 | Sound Controller 1 (Default: Sound Variation) | :x: | :x: | :heavy_check_mark: |
| 71 | 0x47 | Sound Controller 2 (Default: Timbre/Harmonic Quality) | :x: | :x: | :heavy_check_mark: |
| 72 | 0x48 | Sound Controller 3 (Default: Release Time) | :x: | :x: | :heavy_check_mark: |
| 73 | 0x49 | Sound Controller 4 (Default: Attack Time) | :x: | :x: | :heavy_check_mark: |
| 74 | 0x4A | Sound Controller 5 (Default: Brightness) | :x: | :x: | :heavy_check_mark: |
| 75 | 0x4B | Sound Controller 6 (GM2 Default: Decay Time) | :x: | :x: | :heavy_check_mark: |
| 76 | 0x4C | Sound Controller 7 (GM2 Default: Vibrato Rate) | :x: | :x: | :heavy_check_mark: |
| 77 | 0x4D | Sound Controller 8 (GM2 Default: Vibrato Depth) | :x: | :x: | :heavy_check_mark: |
| 78 | 0x4E | Sound Controller 9 (GM2 Default: Vibrato Delay) | :x: | :x: | :heavy_check_mark: |
| 79 | 0x4F | Sound Controller 10 (GM2 Default: Undefined) | :x: | :x: | :heavy_check_mark: |
| 80 | 0x50 | General Purpose Controller 5 | :x: | :x: | :heavy_check_mark: |
| 81 | 0x51 | General Purpose Controller 6 | :x: | :x: | :heavy_check_mark: |
| 82 | 0x52 | General Purpose Controller 7 | :x: | :x: | :heavy_check_mark: |
| 83 | 0x53 | General Purpose Controller 8 | :x: | :x: | :heavy_check_mark: |
| 84 | 0x54 | Portamento Control | :x: | :x: | :heavy_check_mark: |
| 88 | 0x58 | High Resolution Velocity Prefix | :x: | :x: | :heavy_check_mark: |
| 91 | 0x5B | Effects 1 Depth (Default: Reverb Send Level) | :heavy_check_mark: | :warning:\[1\]| :heavy_check_mark: |
| 92 | 0x5C | Effects 2 Depth (Default: Tremolo Depth) | :x: | :x: | :heavy_check_mark: |
| 93 | 0x5D | Effects 3 Depth (Default: Chorus Send Level) | :heavy_check_mark: | :warning:\[1\]| :heavy_check_mark: |
| 94 | 0x5E | Effects 4 Depth (Default: Celeste \[Detune\] Depth) | :x: | :x: | :heavy_check_mark: |
| 95 | 0x5F | Effects 5 Depth (Default: Phaser Depth) | :x: | :x: | :heavy_check_mark: |
| 96 | 0x60 | Data Increment | :x: | :x: | :heavy_check_mark: |
| 97 | 0x61 | Data Decrement | :x: | :x: | :heavy_check_mark: |
| 98 | 0x62 | Non-Registered Parameter Number (LSB) | :x: | :x: | :heavy_check_mark: |
| 99 | 0x63 | Non-Registered Parameter Number (MSB) | :x: | :x: | :heavy_check_mark: |
| 100 | 0x64 | Registered Parameter Number (LSB) | :x: | :heavy_check_mark: | :heavy_check_mark: |
| 101 | 0x65 | Registered Parameter Number (MSB) | :x: | :heavy_check_mark: | :heavy_check_mark: |
| 110 | 0x6E | EMIDI: Track Designation | :x: | :heavy_check_mark: | :heavy_check_mark: |
| 111 | 0x6F | EMIDI: Track Exclusion / RPG Maker Loop | :x: | :warning:\[2\] | :warning:\[2\] |
| 112 | 0x70 | EMIDI: Program Change | :x: | :heavy_check_mark: | :heavy_check_mark: |
| 113 | 0x71 | EMIDI: Channel Volume | :x: | :heavy_check_mark: | :heavy_check_mark: |
| 116 | 0x74 | EMIDI: Loop Begin | :x: | :heavy_check_mark: | :heavy_check_mark: |
| 117 | 0x75 | EMIDI: Loop End | :x: | :heavy_check_mark: | :heavy_check_mark: |
| 118 | 0x76 | EMIDI: Global Loop Begin | :x: | :heavy_check_mark: | :heavy_check_mark: |
| 119 | 0x77 | EMIDI: Global Loop End | :x: | :heavy_check_mark: | :heavy_check_mark: |
| 120 | 0x78 | All Sound Off | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |
| 121 | 0x79 | Reset All Controllers | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |
| 122 | 0x7A | Local Control On/Off | :x: | :x: | :heavy_check_mark: |
| 123 | 0x7B | All Notes Off | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |
| 124 | 0x7C | Omni Mode Off | :x: | :x: | :heavy_check_mark: |
| 125 | 0x7D | Omni Mode On | :x: | :x: | :heavy_check_mark: |
| 126 | 0x7E | Poly Mode Off (Mono Mode On) | :x: | :heavy_check_mark: | :heavy_check_mark: |
| 127 | 0x7F | Poly Mode On (Mono Mode Off) | :x: | :heavy_check_mark: | :heavy_check_mark: |

#### Notes
1. "Soft Pedal" (CC#67), "Reverb Send Level" (CC#91), and "Chorus Send Level" (CC#93) are not supported by Microsoft GS Wavetable Synth.
2. "RPG Maker Loop" conflicts with "EMIDI: Track Exclusion" (CC#111 for both). An RPG Maker loop point will function only if no EMIDI events are found in the MIDI file.
