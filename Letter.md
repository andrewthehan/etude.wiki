- [Description](#description)
- [Methods](#methods)
  - [`asList`](#aslist)
  - [`fromChar`](#fromchar)
  - [`isValid`](#isvalid)
  - [`iterator`](#iterator)
  - [`stream`](#stream)
  - [Getters](#getters)
    - [`getOffset`](#getoffset)
- [See also](#see-also)

# Description
`Letter` is the lowest level entity in Etude. It can take one of seven possible values: `A`, `B`, `C`, `D`, `E`, `F`, and `G`. Each `Letter` contains an `offset` value determined by its distance from the start of the containing octave.

Source code can be found <a href="https://github.com/andrewthehan/etude/blob/master/src/main/java/etude/theory/Letter.java" target="_blank">here</a>.

# Methods
## `asList`
### Description
There are two overloaded methods for `asList`:

The first returns an `List<Letter>` with all `Letter`s starting from `A` and ending on `G`.
```java
static final List<Letter> asList()
```
The second returns a rotated `List<Letter>` that uses the input `startingLetter` as its starting `Letter`.
```java
static final List<Letter> asList(Letter startingLetter)
```
### Usage
Here is an example usage of `asList`.
```java
List<Letter> letters = Letter.asList(Letter.C);
letters.add(letters.get(0));
// prints "CDEFGABC"
letters.forEach(System.out::print);
```
The first line instantiates a `List<Letter>` containing the `Letter`s `C` to `B`. By adding `letters.get(0)`, the first `Letter` of the list, `C` is added to the end of the list. The contents of `letters` now contains the C Major scale (a special case where there are no sharps or flats). To create scales that contain sharps and flats, use [Key](Key), a `Letter` with the concept of an [`Accidental`](Accidental) or simply use [Scale](Scale).

## `fromChar`
### Description
This method converts the input `letterChar` into a `Letter` object. Because `Letter` is an enum, this method does not instantiate any objects.
```java
static final Letter fromChar(char letterChar)
```
### Usage
Here is an example usage of `fromChar`.
```java
char character = 'a';
Letter letter = Letter.fromChar(character);
// prints "true"
System.out.print(Letter.A == letter);
```
## `isValid`
### Description
This method checks whether the input `letterChar` is a valid character representation of a `Letter`. For the sake of simplifying its use, it accepts both uppercase and lowercase letters. This returns `true` if and only if the `letterChar` is one of the following: `A`, `B`, `C`, `D`, `E`, `F`, `G`, `a`, `b`, `c`, `d`, `e`, `f`, or `g`.
```java
static final boolean isValid(char letterChar)
```
### Usage
Here is an example usage of `isValid`.
```java
char character = 'a';
// prints "true"
System.out.print(Letter.isValid(character));
```
## `iterator`
### Description
There are two overloaded methods for `iterator`:

The first returns an `Iterator<Letter>` with all `Letter`s looped indefinitely starting from `A`.
```java
static final Iterator<Letter> iterator()
```
The second returns an `Iterator<Letter>` with all `Letter`s looped indefinitely that uses the input `startingLetter` as its starting `Letter`.
```java
static final Iterator<Letter> iterator(Letter startingLetter)
```
### Usage
Here is an example usage of `iterator`.
```java
// prints "CDEFGABCDEFGAB..." repeated indefinitely
Letter.iterator(Letter.C).forEachRemaining(System.out::print);
```
## `stream`
### Description
There are two overloaded methods for `stream`:

The first returns an `Stream<Letter>` with all `Letter`s looped indefinitely starting from `A`.
```java
static final Stream<Letter> stream()
```
The second returns an `Stream<Letter>` with all `Letter`s looped indefinitely that uses the input `startingLetter` as its starting `Letter`.
```java
static final Stream<Letter> stream(Letter startingLetter)
```
### Usage
Here is an example usage of `stream`.
```java
// prints "CDEFGABC"
Letter.stream(Letter.C).limit(8).forEach(System.out::print);
```
## Getters
## `getOffset`
### Description
This method returns the `offset` amount for the `Letter`.
```java
final int getOffset()
```
The follow table lists each `Letter` with its corresponding `offset` value.

| Letter | Offset |
|--------|--------|
| A      | 9      |
| B      | 11     |
| C      | 0      |
| D      | 2      |
| E      | 4      |
| F      | 5      |
| G      | 7      |

##### Where did these `offset` values come from? 
The `offset` values come from each `Letter`'s distance from the start of the containing octave following the conventions established by the [Scientific Pitch Notation](https://en.wikipedia.org/wiki/Scientific_pitch_notation). The convention starts each new octave on `C`. This is why the `offset` value for `C` is 0. Similarly, the note at the end of an octave, `B`, has the largest `offset` value, 11.

# See also
- [`Key`](Key), a `Letter` with the concept of an [`Accidental`](Accidental).
- [`Pitch`](Pitch), a `Letter` with the concepts of an [`Accidental`](Accidental) and an `octave`.
- [`Note`](Note), a `Letter` with the concepts of an [`Accidental`](Accidental), an `octave`, and a [`Value`](Value).