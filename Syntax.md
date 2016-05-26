# Syntax of code
The syntax used to program in TabCoding is the following:

**START()** : It must be the first line of code, it initializes the parsing method.<br>
**Title([name])**: Write in the output file the title of the song.<br>
**AUTHOR([name])**: Write in the output file the name of the author.<br>
**BAR([x]/[y])**: Set the beats as [x]/[y].<br>
**NEWLINE()**: Create a new line in the ouptut text.<br>
**NOTE([c],[t])**: Put on the tab the note on the [c]th string at the [t]th fret.<br>
**CHORD([c])**: Put on the tab the standard chord [c]. Chord are defined using the US standard (from A to G).<br>
**POWERCHORD([c],[t])**: Put on the tab the powerchord using as main note the [t]th fret on the [c]th string.<br>
**STRUMMING([a],[b],[c],[d],[e],[f])**: Starting from the first string put on the tab an ad-hoc chord.<br>
**SLIDEUP([c],[t1],[t2])**: Put on the tab a slide up on the [c]th string starting from the [t1]th fret to the [t2] fret.<br>
**SLIDEDOWN([c],[t1],[t2])**:Like slideup, but down =D<br>
**HAMMER([c],[t1],[t2])**: Put on the tab a hammer-on on the [c]th string starting from the [t1]th fret to the [t2] fret.<br>
**PULLOFF([c],[t1],[t2])**: Put on the tab a pull-off on the [c]th string starting from the [t1]th fret to the [t2] fret.<br>
**PAUSE()**: LET IT GO! Write a pause on the tab and the beats go on of [y]/2.<br>
**PAUSE_G()**: Graphic Pause, it only write a pause on the tab, take your time here, the beats are not increased.


