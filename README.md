# Bun Afaka

A font for **Afaka**, the syllabary of the Ndyuka language (Suriname).
Afaka Atumisi created the script in 1908–1910.

Type Ndyuka in Latin letters. The font shows Afaka.

**Download:** [latest release](https://github.com/jimitori/bunafaka-font/releases/latest), OTF, TTF and WOFF2.
The same files are in [`fonts/`](fonts/).

## Why this font

The Afaka fonts I found have no OpenType rules. To set a Ndyuka text in them, you first rewrite it in
the font's own codes. Bun Afaka does this itself. You can set a Ndyuka text that is already
digitised in Latin without changes.

The signs are drawn by hand. I did not try to make them look like type: Afaka was written with a
pen, in letters and notebooks.

In the manuscripts, one sign has several shapes, which differ from writer to writer. Today the
font has one shape per sign. The next version will add the other shapes.

## How typing works

The font knows the rules of the script. Case does not matter.

| Rule of Afaka | You type | You get |
|---|---|---|
| o and u share one sign | `gu`, `du`, `mu`, `nu` | GO, DO, MO, NO |
| e and i share one sign after l, m, w | `li`, `mi` | LE, ME |
| one sign is two syllables | `ba` / `pa`, `u` / `ku` | BA, U |
| final n and m are not written | `kon`, `kom` | KO |
| | `kona` | KO NA |
| mb, nd, ng read as b, d, g | `mba`, `nda`, `anga` | BA, DA, A GA |
| a long vowel is written twice | `koo` | KO O |
| the old Dutch spelling also works | `ja`, `tja`, `djo`, `nja` | YA, TYA, DYO, NYA |

`se` and `si` stay two different signs.

Afaka has no signs for single consonants. While you type a syllable, a hand-drawn Latin capital
shows the consonant. It changes to the Afaka sign when the syllable is complete.

## Punctuation

| Mark | You type |
|---|---|
| full stop (a long vertical stroke) | `.` `/` `\` `\|` |
| exclamation (a column of small rings) | `!` |
| Halley's comet | `*` |
| question mark (not in the manuscripts, a modern addition) | `?` |

## Licence

SIL Open Font License 1.1, with Reserved Font Name "Bun Afaka". The full text is in [`OFL.txt`](OFL.txt).
You can use, embed and change the font free of charge.
You cannot release a changed version under the name "Bun Afaka".

## Source

M. Everson, *Proposal for encoding the Afáka script in the SMP of the UCS*, WG2 N4132R (2011).
