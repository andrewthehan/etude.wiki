# Java Music Theory API (JMTAPI)

## What?
JMTAPI is a Music Theory API for Java. It focuses on the theory behind music rather than producing sounds. At a high level, this basically means that enharmonic notes are treated as different notes. This nuance may seem trivial in the context of determining whether two notes are enharmonic equivalents but becomes very powerful when applied to more complex concepts such as chords, modes, and intervals.

## Who?
Hi, I'm Andrew Han, a musician and programmer. Having studied the piano since I was 5, I have a strong foundation in and passion for music. I both transcribe and compose music as a hobby and continue to expand my repertoire everyday. More formally, I have completed all 10 levels of the [Certificate of Merit](http://www.mtac.org/programs/performance/certificate-of-merit/) program for advanced piano performance and music theory offered by the [Music Teachers' Association of California](http://www.mtac.org/).

## Why?
JMTAPI was born from an old high school project, a random music generator filled with magic numbers that only generated a very small and specific subset of music. It was comprised of 2 classes, one for the front end, another for the back end. As you can imagine, this was impossible to expand (and didn't generate very good music); in short, it had very _poor_ design.

I decided to scrap it all and put my music theory knowledge to work. Keeping _good_ design in mind, I completely restructured the project decoupling the music generation from the music theory. I expanded the music theory to incorporate more concepts (previously it only included notes and prestructured chords) and eventually decided to even move the music generation to a different project altogether.

Being able to focus solely on the _theory_, I used [Music Theory's entry on Wikipedia](https://en.wikipedia.org/wiki/Music_theory#Fundamentals_of_music) as a checklist and implemented concept after concept. After many iterations, JMTAPI was born.

## Contact
If you have any comments, questions, or suggestions, feel free to contact me at [andrewthehan@gmail.com](mailto:andrewthehan@gmail.com).