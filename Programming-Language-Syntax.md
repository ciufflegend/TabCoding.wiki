#Programming Language Syntax
The syntax used to program in TabCoding is the following:

|COMMAND|DESCRIPTION|
|----|----|
|**START()**|It must always be the first line of code|
|**TITLE(_name_)**|Writes in the output file the title of the song using _name_|
|**AUTHOR(_name_)**|Writes in the output file the name of the author using _name_|
|**BAR(_x_/_y_)**|Sets the beats as _x/y_. Obviously _x_ and _y_ must be integers between 1 and 4|
|**NEWLINE()**|Creates a new line in the ouptut text|
|**NOTE(_t_,_f_)**|Puts on the tab the note on the _t_ th string at the _f_ th fret|
|**CHORD(_c_)**|Puts on the tab the standard chord _c_. Chords are defined using the US standard (A to G)|
|**POWERCHORD(_t_,_f_)**|Puts on the tab the powerchord using as main note the _f_ th fret on the _t_ th string|
|**STRUMMING(_a_,_b_,_c_,_d_,_e_,_f_)**|Starting from the first string puts on the tab a custom chord|
|**SLIDEUP(_c_,_f1_,_f2_)**|Puts on the tab a slide up on the _c_ th string starting from the _f1_ th fret to the _f2_ th fret|
|**SLIDEDOWN(_c_,_f1_,_f2_)**|Like slideup, but down =D|
|**HAMMER(_c_,_f1_,_f2_)**|Puts on the tab a hammer-on on the _c_ th string starting from the _f1_ th fret to the _f2_ th fret|
|**PULLOFF(_c_,_f1_,_f2_)**|Puts on the tab a pull-off on the _c_ th string starting from the _f1_ th fret to the _f2_ th fret|
|**PAUSE()**|Writes a pause on the tab and the beats go on of _y_/2|
|**PAUSE_G()**|Graphic Pause, it only writes a pause on the tab, take your time here, the beats are not increased|


