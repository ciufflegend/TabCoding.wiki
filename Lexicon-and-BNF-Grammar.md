## Grammar

Our grammar is defined by:

- **START** - Necessary to define the beginning of our semantic;
- **TITLE** - Title of the song;
- **AUTHOR** - Author of the song (field not mandatory);
- **BAR** - Beat expressed in quarters (x/4);
-  **SOUND** - Every possible sound that defines a song, can by any of the following:
  - **NOTE**
  - **CHORD**
  - **POWERCHORD**
  - **STRUMMING**
  - **SLIDEUP**
  - **SLIDEDOWN**
  - **HAMMER**
  - **PULLOFF**
  - **PAUSE_G**
  - **NEWLINE**

---
## BNF Grammar

S -> START<br>
START -> TITLE<br>
TITLE -> AUTHOR<br>
TITLE -> BAR<br>
AUTHOR -> BAR<br>
BAR -> SOUND<br>
SOUND -> SOUND<br>
SOUND -> NOTE<br>
SOUND -> CHORD<br>
SOUND -> POWERCHORD<br>
SOUND -> STRUMMING<br>
SOUND ->SLIDEUP<br>
SOUND -> SLIDEDOWN<br>
SOUND ->HAMMER<br>
SOUND -> PULLOFF<br>
SOUND -> PAUSE<br>
SOUND -> PAUSE_G<br>
SOUND -> NEWLINE<br>
<br>
---