Navigate this page:
- [Grammar](#grammar)
- [BNF Grammar](#bnf-grammar)

---

## Grammar

Our grammar is defined by:

- **START** - Necessary to define the beginning of our semantic;
- **TITLE** - Title of the song;
- **AUTHOR** - Author of the song (field not mandatory);
- **BAR** - Beat expressed in quarters (x/4);
-  **SOUND** - Every possible sound that defines a song, can by any of the following:
  - **NOTE** - Single string;
  - **CHORD** - Simply a chord (using US Standard);
  - **POWERCHORD** - [[Definition of Power Chord|https://en.wikipedia.org/wiki/Power_chord]];
  - **STRUMMING** - [[Definition of Strumming|https://en.wikipedia.org/wiki/Strum]];
  - **SLIDEUP** - [[Definition of Slide Up|https://en.wikipedia.org/wiki/Slide_guitar]];
  - **SLIDEDOWN** - [[Definition of Slide Down|https://en.wikipedia.org/wiki/Slide_guitar]]; 
  - **HAMMER** - [[Definition of Hammer-On|https://en.wikipedia.org/wiki/Hammer-on]];
  - **PULLOFF** - [[Definition of Pull-Off|https://en.wikipedia.org/wiki/Pull-off]];
  - **PAUSE_G** - Adds a graphical pause (not incrementing the beats count);
  - **NEWLINE** - Produces a line break.


## BNF Grammar

| START | -> | OUT|
| ---- | ---- | ---- |
| S | -> | START |
| START | -> | TITLE |
| TITLE | -> | AUTHOR |
| TITLE | -> | BAR |
| AUTHOR | -> | BAR |
| BAR | -> | SOUND |
| SOUND | -> | SOUND* |
| SOUND | -> | NOTE |
| SOUND | -> | CHORD |
| SOUND | -> | POWERCHORD |
| SOUND | -> | STRUMMING |
| SOUND | -> | SLIDEUP |
| SOUND | -> | SLIDEDOWN |
| SOUND | -> | HAMMER |
| SOUND | -> | PULLOFF |
| SOUND | -> | PAUSE |
| SOUND | -> | PAUSE_G |
| SOUND | -> | NEWLINE |
---