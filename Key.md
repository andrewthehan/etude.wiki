- [Description](#description)
- [Methods](#methods)
  - [`apply`](#apply)
  - [Accidentals](#accidentals)
    - [`isNone`](#isnone)
    - [`isNatural`](#isnatural)
    - [`isSharp`](#issharp)
    - [`isDoubleSharp`](#isdoublesharp)
    - [`isTripleSharp`](#istriplesharp)
    - [`isFlat`](#isflat)
    - [`isDoubleFlat`](#isdoubleflat)
    - [`isTripleFlat`](#istripleflat)
    - [`none`](#none)
    - [`natural`](#natural)
    - [`sharp`](#sharp)
    - [`doubleSharp`](#doublesharp)
    - [`tripleSharp`](#triplesharp)
    - [`flat`](#flat)
    - [`doubleFlat`](#doubleflat)
    - [`tripleFlat`](#tripleflat)
  - [`isEnharmonic`](#isenharmonic)
  - [`fromOffset`](#fromoffset)
  - [`getOffset`](#getoffset)
  - [`fromString`](#fromstring)
  - [`toString`](#tostring)
  - [`getLetter`](#getletter)
  - [`getAccidental`](#getaccidental)
- [See also](#see-also)

# Description
`Key` is one layer higher than [`Letter`](Letter) containing information about [`Accidental`](Accidental)s.

Source code can be found <a href="https://github.com/andrewthehan/jmtapi/blob/master/src/main/java/jmtapi/theory/Key.java" target="_blank">here</a>.

# Methods
## `apply`
### Description

### Usage
Here is an example usage of `apply`.

# See also
- [`Letter`](Letter), a `Key` without the concept of an [`Accidental`](Accidental).
- [`Pitch`](Pitch), a `Key` with the concept of an `octave`.
- [`Note`](Note), a `Key` with the concepts of an `octave` and a [`Value`](Value).