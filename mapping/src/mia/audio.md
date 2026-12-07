# Audio registers

MIA RAM `$12000-$1205F` (73728-73823)

MIA makes Clementina's sound: four voices, each with a frequency, a
waveform, an envelope, a volume and a stereo position, mixed and played
through two PWM outputs to the audio jack. The voices are set up by writing
their registers in this 96-byte block, and MIA picks up each write on its
next audio tick. A voice can be synced to another or ring-modulated by it,
any voice can go through a resonant filter, and a background sequencer can
play a track from MIA RAM on any voice by itself.

| Range | Holds |
| --- | --- |
| `$12000-$1200F` | The header. |
| `$12010-$1201F` | Voice 0. |
| `$12020-$1202F` | Voice 1. |
| `$12030-$1203F` | Voice 2. |
| `$12040-$1204F` | Voice 3. |
| `$12050-$1205F` | The filter. |

The indexes `$E6-$F0` reach the whole block, each voice, the header, each
voice's sequencer status and the filter
([Index descriptors](../spaces/indexes.md)).

## The header

| Offset | Field | Contents |
| --- | --- | --- |
| `$00` | `VERSION` | The block's layout version, 3. |
| `$01` | `VOLUME` | Master volume, 0-15 (low nibble). 15 at reset. The one header byte a program writes. |
| `$02` | `STATUS` | Bit 0: audio is running. Bit 1: register writes came faster than MIA could take them. |
| `$03` | `CHANNELS` | The number of voices, 4. |
| `$04-$05` | `TICK_RATE` | 24,000, little-endian: the unit of the sequencer's note lengths. |
| `$06` | `FLAGS` | Bit 0: stereo output. |
| `$07-$0F` | | Reserved; write zero. |

## A voice

Voice `v` starts at `$12010 + v × 16`:

| Offset | Field | Contents |
| --- | --- | --- |
| `$00-$01` | `FREQ` | Frequency in Hz × 16, little-endian. A 440 Hz A is 7040, `$1B80`. |
| `$02` | `PULSE_WIDTH` | Where the pulse wave goes high in its cycle, 0-255; 128 is a square wave. |
| `$03` | `ATTACK_DECAY` | Attack rate in the high nibble, decay rate in the low. |
| `$04` | `SUSTAIN_RELEASE` | Sustain level in the high nibble, release rate in the low. |
| `$05` | `WAVEFORM` | One bit per waveform: `$08` sine, `$10` triangle, `$20` sawtooth, `$40` pulse, `$80` noise. 0 is silent. |
| `$06` | `PAN` | Stereo position, signed: -64 left, 0 center, 63 right. |
| `$07` | `CONTROL` | Bit 0 `GATE`: 1 starts the attack, 0 the release. Bit 1: restart the waveform from its beginning. Bit 2 `SYNC`, bit 3 `RING`. |
| `$08` | `VOLUME` | The voice's own volume, 0-255; 255 at reset. |
| `$09-$0B` | `SEQ_NOTE_INDEX`, `SEQ_STATUS` | The sequencer's progress on this voice. MIA rewrites these continuously; read only. |
| `$0C` | `MOD_SOURCE` | Bits 0-1: the voice whose oscillator drives this voice's sync and ring modulation. |
| `$0D-$0F` | | Reserved; write zero. |

Setting the gate bit starts a note, clearing it lets the note fade, as on the
C64's SID.

## The SID's waveforms, sync and ring modulation

Waveform bits `$10`, `$20`, `$40` and `$80` are the SID's triangle, rising
sawtooth, pulse and noise, in the same bits as in the SID's control
register; `$08` adds a sine. Several bits together sound the bitwise AND of
their waveforms, close to the SID's combined waveforms: `$50` is pulse and
triangle. Bits 0-2 must be zero; a value with any of them set silences the
voice. The pulse is high from `PULSE_WIDTH` to the end of each cycle, and the
noise changes 16 times per cycle, as the SID's do.

`SYNC` restarts the voice's waveform each time the voice named by
`MOD_SOURCE` starts the second half of its cycle. `RING` inverts the triangle
(`$10`) while that voice is in the second half of its cycle,
which is the SID's ring modulation. Reset makes each voice's `MOD_SOURCE`
the voice before it, as on the SID: voice 0 follows voice 3, 1 follows 0, 2
follows 1 and 3 follows 2. The sequencer's notes and rests change only the
gate and phase bits, so `SYNC` and `RING` stay set through a track.

## The filter

The filter starts at `$12050`:

| Offset | Field | Contents |
| --- | --- | --- |
| `$00-$01` | `CUTOFF` | Cutoff frequency in Hz, little-endian, up to 20,000; larger values act as 20,000. |
| `$02` | `RESONANCE` | 0 (none, Q 0.71) to 255 (Q 4). |
| `$03` | `MODE` | Bit 0 low-pass, bit 1 band-pass, bit 2 high-pass. |
| `$04` | `ROUTE` | Bit `v` sends voice `v` through the filter. |
| `$05-$0F` | | Reserved; write zero. |

It is one 12 dB/octave state-variable filter, like the SID's. It takes the
routed voices after their envelope, volume and pan, and its output joins the
other voices before the master volume. The modes selected in `MODE` are
added together, so low-pass and high-pass make a notch, and a routed voice
is silent while `MODE` is 0. Reset clears the block, so no voice is filtered
until a program sets `ROUTE`. A SID cutoff register value *n* is about
30 + 5.8 × *n* Hz here, and a SID resonance value *r* about 13 × *r*.

## Sequencer tracks

A track is a list of notes and commands in MIA RAM. Command `$68 + v`
(`AUDIO_SEQ_SET_BASE0-3`) tells voice `v` where its track starts, command
`$63` rewinds and `$64` plays. Tracks can live anywhere in MIA RAM, and
nothing is set aside for them: a voice has no track until a program gives
it one, and reset forgets every voice's track address. The natural home is
the programs' block at `$14000` ([Free MIA RAM](free-ram.md)); BASIC's
`TRACK` puts voice `v`'s track at `$14000 + v × $1000` unless told
otherwise.

A track must not overlap video memory, the input block, this block, the SD
block or another voice's track. The sequencer opcodes are listed in the
reference tables below; the Programmer's Reference explains them.

## Address entries

These are MIA RAM addresses, reached through index windows rather than CPU
`PEEK` and `POKE`. Decimal addresses come first, then hexadecimal and the
field name. Voice 0's fields are explained individually; voices 1-3 repeat
the same layout at 16-byte intervals.

### 73728　　$12000　　AUDIO_VERSION

The layout version of this audio block, currently 3. A program that reads
or writes voice fields can check it before assuming the offsets below have
their present meanings. MIA supplies it; software should not overwrite it.

### 73729　　$12001　　MASTER_VOLUME

The overall output level for all four voices. Only the low four bits are
used, giving levels 0-15; MIA sets 15 at reset. Changing it scales the
mix without changing any voice's own volume byte.

### 73730　　$12002　　AUDIO_STATUS

Bit 0 says the audio engine is running. Bit 1 says register writes arrived
faster than MIA could process them, so some work overflowed its queue.
This is a report from MIA, not the command to enable audio; use the audio
commands for that.

### 73731　　$12003　　AUDIO_CHANNELS

The number of available voices, currently four. It lets software check
the audio layout before assuming voice records 0-3 exist. MIA owns this
byte; it is not a way to request more channels.

### 73732–73733　　$12004–$12005　　AUDIO_TICK_RATE

A little-endian value of 24,000 ticks per second for sequencer note
durations. A track's duration fields are counted in these ticks, which
are separate from the CPU's VIA interrupt rate. This is a description of
the engine's timing, not a writable tempo control.

### 73734　　$12006　　AUDIO_FLAGS

Bit 0 reports stereo output. With stereo available, each voice's `PAN`
byte can move it toward the left or right channel. The other bits are
reserved; a program should not infer extra features from them.

### 73735–73743　　$12007–$1200F　　Header reserved

These nine bytes complete the 16-byte audio header. They have no current
audio fields. Write zero if a program fills the whole header, and do not
use them as private storage because future firmware may assign them.

### 73744–73745　　$12010–$12011　　VOICE_0_FREQ

The frequency for voice 0, stored little-endian in units of one sixteenth
of a hertz. For a 440 Hz tone, write 7,040 (`$1B80`): `$80` to the low byte
and `$1B` to the high byte. This sets pitch; the `GATE` bit at `$12017`
controls whether the note sounds.

### 73746　　$12012　　VOICE_0_PULSE_WIDTH

Where voice 0's pulse wave goes high in each cycle, from 0 to 255: the
wave is low before it and high from it to the end of the cycle, so 128 gives
equal high and low portions. It matters when the voice's waveform at
`$12015` includes the pulse.

### 73747　　$12013　　VOICE_0_ATTACK_DECAY

Two envelope rates in one byte: the high nibble controls how quickly a
gated note rises, and the low nibble controls its decline toward the
sustain level. This is part of voice 0's ADSR envelope. Changing it affects
the next stages the audio engine processes.

### 73748　　$12014　　VOICE_0_SUSTAIN_RELEASE

The high nibble sets the level held while the note's gate remains on;
the low nibble sets how quickly the sound fades after the gate turns off.
Together with `$12013`, it describes voice 0's attack, decay, sustain and
release behavior.

### 73749　　$12015　　VOICE_0_WAVEFORM

Selects the shape of voice 0's sound, one bit per waveform: `$08` sine,
`$10` triangle, `$20` sawtooth, `$40` pulse, `$80` noise, or several of
those bits for a combined wave; 0 is silent. A pulse wave also uses the
width at `$12012`. Selecting a waveform does not
itself start a note; the control byte's gate does that.

### 73750　　$12016　　VOICE_0_PAN

The stereo position of voice 0 as a signed byte. A value of -64 puts it
left, 0 centers it, and 63 puts it right. It changes the mix between the
two outputs rather than the voice's pitch or envelope.

### 73751　　$12017　　VOICE_0_CONTROL

Bit 0 is `GATE`: changing it from 0 to 1 starts the attack of a note, and
clearing it starts release. Bit 1 restarts the waveform's phase from its
beginning. Bit 2, `SYNC`, and bit 3, `RING`, take the voice at `$1201C` as
their source. The sequencer changes the gate and phase bits when it plays a
track, so a program and a track should not independently control the same
voice.

### 73752　　$12018　　VOICE_0_VOLUME

The volume of voice 0 before it is combined with the other voices, from
0 to 255; reset gives it 255. The master volume at `$12001` scales the
whole mix separately. Setting this byte to zero silences this voice without
turning off the audio engine.

### 73753–73754　　$12019–$1201A　　VOICE_0_SEQ_NOTE_INDEX

The sequencer's current note index for voice 0, low byte first. It changes
as the track advances and is for reading progress, not controlling where
the track should jump. Use sequencer commands to start, stop or rewind a
track.

### 73755　　$1201B　　VOICE_0_SEQ_STATUS

The sequencer's status for voice 0. MIA updates it while a track runs, so
a program can tell whether the voice is following a sequence. Treat it as
read-only; writing a voice's ordinary registers is separate from changing
the sequencer's control state.

### 73756　　$1201C　　VOICE_0_MOD_SOURCE

The voice, 0-3 in bits 0-1, whose oscillator drives voice 0's `SYNC` and
`RING` bits. Reset sets it to 3, so voice 0 follows voice 3; voices 1, 2
and 3 follow voices 0, 1 and 2. It changes nothing while both bits are
clear.

### 73757–73759　　$1201D–$1201F　　Voice 0 reserved

The final three bytes of voice 0's 16-byte record are reserved. They are
not extra waveform data or space for a program's track. Write zero when
initializing a whole voice record.

### 73760–73775　　$12020–$1202F　　VOICE_1

Voice 1 repeats voice 0's layout, with each field 16 bytes higher:
frequency at `$12020-$12021`, waveform at `$12025`, gate and phase control
at `$12027`, and volume at `$12028`. Its own sequencer status occupies
`$12029-$1202B`. Changes here affect voice 1 only, apart from the shared
master volume in the header.

### 73776–73791　　$12030–$1203F　　VOICE_2

Voice 2 has the same 16-byte record, starting at `$12030`: frequency first,
then pulse width, envelope, waveform, pan, control and volume. Its
sequencer state is at offsets `$09-$0B` within the record. Add `$20` to a
voice 0 field address to find the corresponding voice 2 field.

### 73792–73807　　$12040–$1204F　　VOICE_3

Voice 3 is the fourth and last record. Add `$30` to a voice 0 address to
find the same field here: for example, `$12047` is its gate/control byte.
Its sequencer can follow a separate track from the other three voices.

### 73808–73809　　$12050–$12051　　FILTER_CUTOFF

The filter's cutoff frequency in hertz, low byte first. 1,000 Hz is
`$03E8`. Values above 20,000 act as 20,000.

### 73810　　$12052　　FILTER_RESONANCE

How strongly the filter rings at the cutoff: 0 is none (Q 0.71), 255 is the
most (Q 4). The SID's four-bit resonance *r* is about 13 × *r*.

### 73811　　$12053　　FILTER_MODE

Bit 0 low-pass, bit 1 band-pass, bit 2 high-pass. The selected outputs are
added, so 5 is a notch. While it is 0 the voices routed to the filter are
silent.

### 73812　　$12054　　FILTER_ROUTE

Bit `v` sends voice `v` through the filter instead of straight to the mix.
Reset clears it, so nothing is filtered until a program sets a bit.

### 73813–73823　　$12055–$1205F　　Filter reserved

The rest of the filter block is reserved. Write zero when initializing the
whole block.

## Compact audio tables and sequencer opcodes

{{#include ../../../tables/mia-audio.md}}
