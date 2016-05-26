#Programming Language Syntax and Semantics

Navigate this page:<br>
- [Syntax](https://github.com/ciufflegend/TabCoding/wiki/Programming-Language-Syntax#syntax)<br>
- [Semantics](https://github.com/ciufflegend/TabCoding/wiki/Programming-Language-Syntax#semantics)


##Syntax

The syntax used to program in TabCoding is the following:

|COMMAND|SEMANTICS|
|----|----|
|**START()**|It must always be the first line of code|
|**TITLE(_name_)**|Writes in the output file the title of the song using _name_|
|**AUTHOR(_name_)**|Writes in the output file the name of the author using _name_|
|**BAR(_x_/_y_)**|Sets the beats as _x/y_|
|**NEWLINE()**|Creates a new line in the ouptut text|
|**NOTE(_t_,_f_)**|Puts on the tab the note on the _t_ th string at the _f_ th fret|
|**CHORD(_c_)**|Puts on the tab the standard chord _c_. Chords are defined using the US standard (A to G)|
|**POWERCHORD(_t_,_f_)**|Puts on the tab the powerchord using as main note the _f_ th fret on the _t_ th string|
|**STRUMMING(_f1_,_f2_,_f3_,_f4_,_f5_,_f6_)**|Starting from the first string puts on the tab a custom chord.|
|**SLIDEUP(_t_,_f1_,_f2_)**|Puts on the tab a slide up on the _c_ th string starting from the _f1_ th fret to the _f2_ th fret|
|**SLIDEDOWN(_t_,_f1_,_f2_)**|Like slideup, but down =D|
|**HAMMER(_t_,_f1_,_f2_)**|Puts on the tab a hammer-on on the _c_ th string starting from the _f1_ th fret to the _f2_ th fret|
|**PULLOFF(_t_,_f1_,_f2_)**|Puts on the tab a pull-off on the _c_ th string starting from the _f1_ th fret to the _f2_ th fret|
|**PAUSE()**|Writes a pause on the tab and the beats go on of _y_/2|
|**PAUSE_G()**|Graphic Pause, it only writes a pause on the tab, take your time here, the beats are not increased|

**Please note that whenever a number greater than 9 is needed, the specific command must be executed twice (i.e. to obtain a strumming on the 15th frets, the necessary code is STRUMMING(1,1,1,1,1,1) STRUMMING(5,5,5,5,5,5)).**



##Semantics
In order to attain to the defined semantics rules:

- _x_ and _y_ must be integers between 1 and 4;
- _f_ must be an integer between 0 and 9. If a command is used twice (i.e. for frets), the combination of _f_ s must be lower than 24; 
- _t_ must be an integer beetween 1 and 6;
- _c_ must be a character between 'A' and 'G';


