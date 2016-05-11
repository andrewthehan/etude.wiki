- [Description](#description)
- [Methods](#methods)
  - [`apply`](#apply)
  - [`isEnharmonic`](#isenharmonic)
  - [`fromOffset`](#fromoffset)
  - [`fromString`](#fromstring)
  - [`toString`](#tostring)
  - [Accidentals](#accidentals)
    - [`none`](#none)
    - [`natural`](#natural)
    - [`sharp`](#sharp)
    - [`doubleSharp`](#doublesharp)
    - [`tripleSharp`](#triplesharp)
    - [`flat`](#flat)
    - [`doubleFlat`](#doubleflat)
    - [`tripleFlat`](#tripleflat)
  - [Getters](#getters)
    - [`getAccidental`](#getaccidental)
    - [`getOffset`](#getoffset)
    - [`getLetter`](#getletter)
    - [`isNone`](#isnone)
    - [`isNatural`](#isnatural)
    - [`isFlat`](#isflat)
    - [`isDoubleFlat`](#isdoubleflat)
    - [`isTripleFlat`](#istripleflat)
    - [`isSharp`](#issharp)
    - [`isDoubleSharp`](#isdoublesharp)
    - [`isTripleSharp`](#istriplesharp)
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