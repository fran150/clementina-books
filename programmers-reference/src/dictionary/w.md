# W

## WAIT

**Statement** · `WAIT address,mask[,invert]`

Waits until a byte in memory changes. `WAIT` reads *address* over and over,
turns the bits that are set in *invert* the other way, and ANDs the result
with *mask*. When that is not 0, the program goes on.

| Argument | Range | Meaning |
| --- | --- | --- |
| *address* | 0-65535 | The address, in the 6502's memory. |
| *mask* | 0-255 | The bits to look at. |
| *invert* | 0-255 | Bits to turn the other way first; 0 if left out. With *invert* equal to *mask*, `WAIT` waits for those bits to be 0. |

Ctrl-C does not stop `WAIT`. If the bits never change, the machine has to
be reset.

```basic
10 POKE $02BC,6
20 WAIT $02BC,4: PRINT "BIT 2 IS SET"
30 WAIT $02BC,1,1: PRINT "BIT 0 IS CLEAR"
```

```text
BIT 2 IS SET
BIT 0 IS CLEAR
```

`WAIT` is meant for bytes that something other than the program changes,
such as machine code running from an interrupt. To wait for a length of
time, use `DELAY`.

See also: [PEEK](p.md#peek), [DELAY](d.md#delay), [AND](operators.md#and).

## WAVE

**Statement** · `WAVE voice,waveform`

Chooses the waveforms of a voice, which give it its sound. The change takes
effect at once, also on a note that is sounding.

| Argument | Range | Meaning |
| --- | --- | --- |
| *voice* | 0-3 | The voice. |
| *waveform* | 0-248 | 8 sine, 16 triangle, 32 sawtooth, 64 pulse, 128 noise, or several added together; 0 is silent. |

The numbers are the Commodore 64 SID's waveform bits, with 8 for a sine.
Several added together sound combined, as on the SID: 80 is pulse and
triangle ([Sound](../basic/sound.md#the-sids-sound)). A number that is not
such a sum gives `?ILLEGAL QUANTITY ERROR`. Voices start with the pulse
wave, whose width `PULSE` sets.

```basic
10 SNDON: ADSR 0,0,8,12,6: W=8
20 FOR I=1 TO 5
30 WAVE 0,W: NOTE 0,48: DELAY 400: GATE 0,0: DELAY 200
40 W=W*2: NEXT
```

plays middle C with each waveform in turn: sine, triangle, sawtooth, pulse
and noise.

See also: [PULSE](p.md#pulse), [ADSR](a.md#adsr), [NOTE](n.md#note),
[Sound](../basic/sound.md).
