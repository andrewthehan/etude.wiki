**Work In Progress.**

# Java Music Theory API (JMTAPI)

## What is JMTAPI?

JMTAPI is a Music Theory API for Java.

## Basic Usage

### Creating Pitch Objects

    Pitch pitch;

    // new Pitch(key, octave);
    pitch = new Pitch(new Key(Letter.C), 4);
    System.out.println(pitch); // C4(48)

    pitch = new Pitch(new Key(Letter.G, Accidental.FLAT), 4);
    System.out.println(pitch); // Gb(54)
    
    // Pitch.fromString(pitchString);
    pitch = Pitch.fromString("C4");
    System.out.println(pitch); // C4(48)

    pitch = Pitch.fromString("Gb4");
    System.out.println(pitch); // Gb4(54)

    // Pitch.fromProgramNumber(programNumber);
    pitch = Pitch.fromProgramNumber(48);
    System.out.println(pitch); // C4(48)

    pitch = Pitch.fromProgramNumber(54);
    System.out.println(pitch); // Gb4(54)