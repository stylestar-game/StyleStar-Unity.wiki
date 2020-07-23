> [[English|EN: SSF format specifications]] • [[日本語|JA: SSF形式の仕様]]

# StyleStar File (.SSF) Format Specifications v1.0

## Comments
Any line that starts with `//`, or the portion afterward of any line that contains `//`, is a comment and should not be read.

## Timing
SSF files are timed in measures and ticks.

Measures are defined as 4 beats.

Ticks are defined as 1/192nd of a measure, which equals 1/48th of a beat. (This is equivalent to StepMania’s system.)

Both measures and ticks must be an integer.

## Metadata
Each SSF file should contain the following lines of metadata at minimum.

* `#VERSION 1.0`
    * The version of the format used. Older versions of SSF do not have this line.
* `#DESIGNER "John Doe"`
    * The moniker of the person who wrote the chart file.
* `#DIFFICULTY `_\<enum>_
    * The difficulty category of the chart:
        * `0` = Easy
        * `1` = Normal
        * `2` = Hard
* `#PLAYLEVEL `_\<integer>_
    * The Style Level of the chart. Should be between 1 and 15.
* `#REQUEST "ticks_per_beat 480"`
* `#TIL00: ""`
* `#HISPEED 00`
    * These are lines automatically added by Ched, and it does absolutely nothing with StyleStar. It is safe to remove these.

In addition, there are song-level metadata that should be included in the SSI file.

## BPM definitions and changes
BPM changes are defined by defining up to 1295 unique BPMs, and changing the tempo by reference.

* `#BPM01: 128`
    * This line sets BPM #01 to 128.
* `#BPM02: 144`
    * This line sets BPM #02 to 144.
* `#BPMC01: 000.000`
    * This line changes the BPM to BPM #01 at 0 measures in.
* `#BPMC02: 000.096`
    * This line changes the BPM to BPM #02 at [0&nbsp;<sup>96</sup>/<sub>192</sub> measures in](#Timing). (i.e. 2 beats in).
* `#BPMC01: 001.000`
    * This line changes the BPM back to BPM #01 at 1 measure in.

BPM IDs count up in Base 36: 0-9 and A-Z. BPM IDs are not case sensitive, and normalized to uppercase. That is, BPM IDs start from 01 and end at ZZ. So if you ever want to chart IDM, the file format can't stop you.

## Notes

Note data starts with the line `#NOTES` and ends with the line `#ENDNOTES`.

### Measures
Notes are written in measures. By default, measures contain 4 beats. 

Measures begin with:
* ```mmm```

And all notes begin with:
* ```ttt:nnn[,nnn[,nnn[...]]]```

where:

* ``m`` = measure number, starting from 0
* ``ttt`` = [ticks](#Timing)
* ``nnn`` = note data
* Leading zeros are not strictly required, but suggested stylistically.
* ``ttt`` should be in ascending order, though it is not required.
* Empty measures can be skipped.
* Measures do not need to be in chronological order (but probably should be).

### Note data
Notes can be defined after the tick number, as follows:

Note classes 0 and 1 (Taps) are defined as:
``clw``
where:
``c`` = note class
``l`` = lane (starting from the left at 0, in hex)
``w`` = note width (in number of lanes - 1 in hex)

Note classes 2 and 3 (Downs and Jumps) do not require ``l`` and ``w``. Half-width Jumps present in versus mode are not supported.

Note classes 4 and above (Holds, Slides, and Skids) require ID numbers. Notes requiring ID numbers are defined as:
``cilw``
where:
``c`` = note class
``i`` = note ID (in base36)
``l`` = lane (starting from the left at 0, in hex)
``w`` = note width (in number of lanes - 1, in hex)

Complex Skid Waypoints and Complex Skid Ends require two lane and note widths:
``cilwLW``
where:
``c`` = note class
``i`` = note ID (in base36)
``l`` = starting lane (starting from the left at 0, in hex)
``w`` = starting note width (in number of lanes - 1, in hex)
``L`` = ending lane (starting from the left at 0, in hex)
``W`` = ending note width (in number of lanes - 1, in hex)

Simple Skid Waypoints and Simple Skid Ends take only the ending lane and note width, and assume the starting lane and note width is the same as the last defined lane and note width.

### List of note classes
* 0 = Left Step
* 1 = Right Step
* 2 = Jump
* 3 = Down
* 4 = Left Hold/Slide Start
* 5 = Right Hold/Slide Start
* 6 = Slide Waypoint (side determined by matching ID)
* 7 = Hold/Slide End (side determined by matching ID)
* 8 = Simple Skid Waypoint (side determined by matching ID)
* 9 = Complex Skid Waypoint (side determined by matching ID)
* A = Simple Skid End (side determined by matching ID)
* B = Complex Skid End (side determined by matching ID)

## Sample
### Taps
![](https://lh3.googleusercontent.com/HOaiLmPXYNntrG6d0HJNqdhW_FtgB7HWMTIUTleQvAoEYT3E6i2hQPPbPvbPAtxcunjTXdgexFdM)
```
000 // measure 0
000:194, // beat 0, right tap, col 9, width 5
096:024, // beat 2, left tap, col 2, width 5
```
### Tails
![](https://lh3.googleusercontent.com/AOlnKOwZ2HcaVdDrqORnnv6-0Zt9Dc7I_RJ5cVZ3cAGS4SO_oGzpET93Ah9Zo3kO_go88v0QiQEx)
```
000
000:5X94, // right hold start, ID "X", col 9, width 5
048:7X83, // hold end, ID "X", col 8, width 4
// (this frees the ID "X" to be reused)
096:4X24, // left hold start, ID "X", col 2, width 5
144:7X43, // hold end, ID "X", col 4, width 4
```
### Skids and Down
![](https://lh3.googleusercontent.com/D0gEnQqWxmLyHP7dCqUe_whtbMctmoMG7h1yE34ifoFG2LuW9z9kOf3JGVg2ZrPNUcid5GnfnksN)
```
000
000:4X24,  5Y94,   // start holds
048:9X4324,9Y8394, // complex skids; side determined by ID
096:9X4324,9Y8394,
144:7X24,  7Y94,   3
```
### Simple Skids
![](https://lh3.googleusercontent.com/VuedmVmZ1u3YkmVQzJbPvecu2B5ka7dPTuglZm3fU5zLcsFtyweK1f-rcHCk-hWn2mZaGpiXvWv6)
```
000 // using simple
000:4X24,
048:8X64,
096:AXA4,5Y24,
144:     8Y64,
```
or
```
000 // using complex
000:4X24,
048:9X2464,
096:BX64A4,5Y24,
144:       9Y2464,
```
### Slides and Jump
![](https://lh3.googleusercontent.com/TiYuy5Shn8Y2ksX81y9tam40tScMtPsUQHiZ2Z81E8cTx7HovftIqnPj0ff9nHQc4pKzSTZjEEBP)
Waypoints shown for clarity.
```
000
000:4X24,5Y24,
024:6X64,
048:6X84,
096:6X94,
144:7X94,7Y24,2, // jumps should NOT implicitly end holds
