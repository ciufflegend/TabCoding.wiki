# Syntax of code
The syntax used to program in TabCoding is the following:

|COMMAND|DESCRIPTION|
|----|----|
|**START()**|It must be the first line of code, it initializes the parsing method|
|**Title([name])**|Write in the output file the title of the song|
|**AUTHOR([name])**|Write in the output file the name of the author|
|**BAR([x]/[y])**|Set the beats as [x]/[y]|
|**NEWLINE()**|Create a new line in the ouptut text|
|**NOTE([c],[t])**|Put on the tab the note on the [c]th string at the [t]th fret|
|**CHORD([c])**|Put on the tab the standard chord [c]. Chord are defined using the US standard (from A to G)|
|**POWERCHORD([c],[t])**|Put on the tab the powerchord using as main note the [t]th fret on the [c]th string|
|**STRUMMING([a],[b],[c],[d],[e],[f])**|Starting from the first string put on the tab an ad-hoc chord|
|**SLIDEUP([c],[t1],[t2])**|Put on the tab a slide up on the [c]th string starting from the [t1]th fret to the [t2] fret|
|**SLIDEDOWN([c],[t1],[t2])**|Like slideup, but down =D|
|**HAMMER([c],[t1],[t2])**|Put on the tab a hammer-on on the [c]th string starting from the [t1]th fret to the [t2] fret|
|**PULLOFF([c],[t1],[t2])**|Put on the tab a pull-off on the [c]th string starting from the [t1]th fret to the [t2] fret|
|**PAUSE()**|LET IT GO! Write a pause on the tab and the beats go on of [y]/2|
|**PAUSE_G()**|Graphic Pause, it only write a pause on the tab, take your time here, the beats are not increased|


