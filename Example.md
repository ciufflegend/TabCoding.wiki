Here it ia an example of a standard input file:

**input.txt**
```
START

TITLE(summer_of_sixtynine)
AUTHOR(bryan_adams)
BAR(4/4)

STRUMMING(-,-,0,2,3,-)
PAUSE()
STRUMMING(-,-,0,2,-,-)
PAUSE()
STRUMMING(-,-,0,2,3,-)
STRUMMING(-,-,0,2,-,-)
STRUMMING(-,-,0,2,-,-)
STRUMMING(-,-,0,2,-,-)

STRUMMING(-,-,0,2,-,-)
STRUMMING(-,-,0,2,-,-)
STRUMMING(-,-,0,2,-,-)
STRUMMING(-,-,0,2,-,-)
STRUMMING(-,-,0,2,-,-)
STRUMMING(-,-,0,2,-,-)
STRUMMING(-,0,0,-,-,-)
PAUSE()

STRUMMING(-,-,0,2,3,-)
PAUSE()
STRUMMING(-,-,0,2,-,-)
PAUSE()
STRUMMING(-,-,0,2,3,-)
STRUMMING(-,-,0,2,-,-)
STRUMMING(-,-,0,2,-,-)
STRUMMING(-,-,0,2,-,-)

STRUMMING(-,-,0,2,-,-)
STRUMMING(-,-,0,2,-,-)
STRUMMING(-,-,0,2,-,-)
STRUMMING(-,-,0,2,-,-)
STRUMMING(-,-,0,2,-,-)
STRUMMING(-,-,0,2,-,-)
STRUMMING(-,-,0,2,3,-)
PAUSE()

STRUMMING(-,0,2,2,-,-)
PAUSE()
STRUMMING(-,0,2,-,-,-)
STRUMMING(-,0,2,2,-,-)
PAUSE()
STRUMMING(-,0,2,-,-,-)
STRUMMING(-,0,2,-,-,-)
STRUMMING(-,0,2,-,-,-)

STRUMMING(-,-,0,2,-,-)
STRUMMING(-,-,0,2,-,-)
STRUMMING(-,-,0,2,-,-)
STRUMMING(-,-,0,2,-,-)
STRUMMING(-,-,0,2,-,-)
STRUMMING(-,-,0,2,-,-)
STRUMMING(-,0,0,2,-,-)
PAUSE()

LINE()

NOTE(6,0)
NOTE(2,3)
NOTE(4,2)
NOTE(6,2)
NOTE(5,3)
NOTE(4,2)
NOTE(6,3)
NOTE(5,3)

NOTE(4,2)
NOTE(6,2)
NOTE(5,3)
NOTE(4,2)
NOTE(6,0)
NOTE(4,2)
NOTE(6,2)
NOTE(4,2)

NOTE(5,0)
NOTE(4,2)
NOTE(3,2)
NOTE(5,2)
NOTE(4,2)
NOTE(3,2)
NOTE(5,3)
NOTE(4,3)

NOTE(3,2)
NOTE(5,2)
NOTE(4,2)
NOTE(3,2)
NOTE(5,0)
NOTE(3,2)
NOTE(5,2)
NOTE(3,2)
```
And here's the output file:

**output.txt**
```
SUMMER_OF_SIXTYNINE
BRYAN_ADAMS
4\4
 
 
 |--------|--------|--------|--------|--------|--------|
 |3---3---|--------|3---3---|------3-|--------|--------|
 |2-2-2222|222222--|2-2-2222|2222222-|2--2----|2222222-|
 |0-0-0000|0000000-|0-0-0000|0000000-|2-22-222|0000000-|
 |--------|------0-|--------|--------|0-00-000|------0-|
 |--------|--------|--------|--------|--------|--------|
 
 
 0--2--3-|-2--0-2-|--------|--------|
 ----3--3|--3-----|0--2--3-|-2--0-2-|
 --2--2--|2--2-2-2|-2--2--3|--2-----|
 --------|--------|--2--2--|2--2-2-2|
 -3------|--------|--------|--------|
 --------|--------|--------|--------|
 ```
 