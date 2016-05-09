# Letter
## Description
A `letter` is the lowest level entity in JMTAPI. It can take one of seven possible values: `A`, `B`, `C`, `D`, `E`, `F`, and `G`. Because JMTAPI adheres to the conventions established by the [Scientific Pitch Notation](https://en.wikipedia.org/wiki/Scientific_pitch_notation), each `letter` contains an `offset` value determined by its offset distance from the start of every new octave.

## Methods
### Static
- [`iterator`](#iterator)
- [`asList`](#asList)
- [`fromChar`](#fromChar)

### Instance
- [`getOffset`](#getOffset)

## `iterator`
### Description
There are two overloaded methods for `iterator`:

    static final Iterator<Letter> iterator()

returns an `Iterator<Letter>` with all `Letter`s starting from `A` and ending on `G`. The other,

    static final Iterator<Letter> iterator(Letter startingLetter)

returns a rotated `Iterator<Letter>` that uses the input `startingLetter` as its starting `Letter`.

### Usage
#### Basic
One simple use for `iterator` is to generate a scale.

    // prints "CDEFGAB"
    Letter.iterator(Letter.C).forEachRemaining(System.out::print);

While resembling the C Major scale, this is obviously missing the last `C` to complete the full scale. 

#### Advanced
todo


