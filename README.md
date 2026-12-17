# Palestinian Arabic word frequency list

1,028 words of spoken Palestinian Arabic, ranked by how many sentences they appear in. Each one has Arabic script, a Latin spelling and an English meaning.

The data is one file: [`palestinian-arabic-word-frequency.csv`](palestinian-arabic-word-frequency.csv) (UTF-8, comma separated, with a header row). It's a copy of the list published at [tfaddalu.com](https://tfaddalu.com/tools/palestinian-arabic-frequency-list), where many of the words link to a page with audio. This copy is the version dated 1 December 2026.

## First rows

| rank | word | arabic | meaning | part_of_speech | sentences |
|---|---|---|---|---|---|
| 1 | u- | وْ | and | | 148 |
| 2 | min | مِن | from; out of | | 141 |
| 3 | kteer | كْتِير | very; much; many | | 115 |
| 4 | bass | بَسّ | only; but | | 110 |

## Columns

| Column | What's in it |
|---|---|
| `rank` | Position by sentence count. Tied words share a rank, and the next rank skips ahead. |
| `word` | Dictionary form in Latin letters. The letter ع is written `3` and ح is written `7`. `2` is a glottal stop, and capital `S`, `D`, `T`, `Z` are the heavy consonants. Case matters. |
| `arabic` | The same word in Arabic script, with vowel marks. |
| `meaning` | English meanings, separated by semicolons. |
| `part_of_speech` | `noun`, `verb`, `adj` and so on. Empty for 430 words. Pronouns are tagged `pronoun`, except one tagged `pron`. |
| `sentences` | Number of sentences the word appears in. |

Four spellings (`2areeb`, `khalaS`, `7all`, `daar`) appear on two rows each, so don't use `word` as a unique key.

## How the words were counted

The corpus is the 1,382 sentences and dialogue lines in the lessons of [Tfaddalu](https://tfaddalu.com), an app for learning Palestinian Arabic (corpus version 0.5.0). A word gets one point for each sentence it's in. Forms are grouped under their dictionary entry, so *byoot* (houses) and *il-beet* (the house) both count toward *beet*.

168 words appear in ten or more sentences. 754 appear in at least two.

## Limits

These sentences were written to teach. Nobody recorded them on the street. Words that lessons like to use, such as *jaar* (neighbor) and *mudeer* (manager), rank higher here than they would in real conversation.

The corpus is small, too. From rank 437 down, every word appears in three sentences or fewer, so don't read much into the order there. The last 274 words occur in one sentence each. The dialect is urban Palestinian.

## License and citation

[CC BY 4.0](LICENSE). Use it in a deck, a paper or an app, commercial or not, and credit the source with a link:

> Tfaddalu, "Palestinian Arabic word frequency list", 2026. https://tfaddalu.com/tools/palestinian-arabic-frequency-list (CC BY 4.0)

If you changed the data, say so.

## Corrections

Open an issue here or write to contact@bobolabs.fi. The list is published by [Bobo Labs](https://bobolabs.fi), the company behind Tfaddalu.
