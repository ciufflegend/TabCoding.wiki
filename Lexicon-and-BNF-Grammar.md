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