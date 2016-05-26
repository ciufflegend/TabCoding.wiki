Navigate this page:
- [Metasyntax](#metasyntax)<br>
 - [Nonterminal Symbols](#nonterminal-symbols)
 - [Terminal Symbols](#terminal-symbols)
- [BNF Grammar](#bnf-grammar)

---

## Metasyntax

A metasyntax is defined by [nonterminal symbols](#nonterminal-symbols), [terminal symbols](#terminal-symbols) and metasymbols (which we won't cover since these are a common element to every grammar).

###  Nonterminal Symbols

- **START** - Necessary to define the beginning of our semantic;
- **TITLE** - Title of the song;
- **AUTHOR** - Author of the song (field not mandatory);
- **BAR** - Beat expressed in quarters (x/4);
-  **SOUND** - Every possible sound that defines a song, can by any of the following:
  - **NOTE** - Single note;
  - **CHORD** - Simply a chord (using US Standard);
  - **POWERCHORD** - [[Definition of Power Chord|https://en.wikipedia.org/wiki/Power_chord]];
  - **STRUMMING** - [[Definition of Strumming|https://en.wikipedia.org/wiki/Strum]];
  - **SLIDEUP** - [[Definition of Slide Up|https://en.wikipedia.org/wiki/Slide_guitar]];
  - **SLIDEDOWN** - [[Definition of Slide Down|https://en.wikipedia.org/wiki/Slide_guitar]]; 
  - **HAMMER** - [[Definition of Hammer-On|https://en.wikipedia.org/wiki/Hammer-on]];
  - **PULLOFF** - [[Definition of Pull-Off|https://en.wikipedia.org/wiki/Pull-off]];
  - **PAUSE_G** - Adds a graphical pause (not incrementing the beats count);
  - **NEWLINE** - Produces a line break.

### Terminal Symbols

The terminal symbols we'll use are: <br>

- Numbers from 1 to 4 for defining the beat;
- Numbers from 1 to 24 for defining the frets;
- Numbers from 1 to 6 for defining strings;
- Characters from 'A' to 'F' for defining notes;
- Words _pause_ and _pause_g_ for defining the normal pause and the graphical pause;
- Word _newline_ in order to start a new line;
- All the words from the dictionary for defining Author and title of the song.


## BNF Grammar

| START | → | OUT|
| ---- | ---- | ---- |
| S | → | START |
| START | → | TITLE |
| TITLE | → | '(' WORD ')'AUTHOR |
| TITLE | → | '(' WORD ')'BAR |
| AUTHOR | → | '(' WORD ')'BAR |
| BAR | → | '(' A '/' A ')' SOUND |
| SOUND | → | SOUND |
| SOUND | → | NOTE |
| NOTE | → | '(' T ',' F ')'|
| SOUND | → | CHORD |
| CHORD | → | '(' C ')' |
| SOUND | → | POWERCHORD |
| POWERCHORD | → |'(' T ',' F ')'| 
| SOUND | → | STRUMMING |
| STRUMMING | → |'(' F ',' F ',' F ',' F ',' F ',' F ')'|
| SOUND | → | SLIDEUP |
| SLIDEUP | → | '(' C ',' F ',' F ')' |
| SOUND | → | SLIDEDOWN |
| SLIDEDOWN | → | '(' C ',' F ',' F ')' |
| SOUND | → | HAMMER |
| HAMMER | → | '(' C ',' F ',' F ')' |
| SOUND | → | PULLOFF |
| PULLOFF | → | '(' C ',' F ',' F ')' |
| SOUND | → | PAUSE |
| PAUSE | → | 'pause' |
| SOUND | → | PAUSE_G |
| SOUND | → | 'pause_g' |
| SOUND | → | NEWLINE |
| NEWLINE | -> | 'newline' |
| A (beAt) | → | 1..4 |
| F (Fret) | → | 1..24 |
| T (sTring)| → | 1..6 |
| C (Chord)| → | 'A'..'F' |
| WORD | → | _All the vocabulary_ |

---