# MP3-Hebrew-BHSA

Verse-by-verse Bible audio dataset in MP3 format — Hebrew word-level and lexeme-level audio for the Hebrew Old Testament (**BHSA**).

## Dataset Overview

- **Text:** Hebrew Old Testament (BHSA; books 1–39 of the accordbible numbering)
- **Language / Voice:** Hebrew (`he-IL-AvriNeural`)
- **Coverage:** 39 books, 929 chapters, 23,144 verses
- **Audio:** 846,714 MP3 files: 420,133 word audio files plus 426,581 lexeme audio files (`lex_` prefixed), one per word position — every word of the Hebrew Bible in running order, with the lexeme (dictionary headword) form alongside it
- **Archives:** 143 `.zip` files (~9.08 GB total; each archive is under 99 MB to comply with GitHub file size limits, with longer books split by chapter range)

### Directory & File Structure

Extracting all `.zip` archives into a single directory produces one folder per chapter, one word MP3 per word position, and one lexeme MP3 per word position:

```text
<book>_<chapter>/BHSA_<book>_<chapter>_<verse>_<word_id>.mp3
<book>_<chapter>/lex_BHSA_<book>_<chapter>_<verse>_<word_id>.mp3
```

For example, the first words of Genesis 1 are stored at:

```text
1_1/BHSA_1_1_1_1.mp3
1_1/lex_BHSA_1_1_1_1.mp3
```

Zip filenames pair the book numbers with the book names, followed by the chapter range when a book is split, e.g. `19_Psalms_1-27.zip`, `39_Malachi.zip`.

## How It Was Generated

This audio dataset was synthetically generated using AI text-to-speech rather than human narration:

- **Script:** [`build_audio_hebrew_word_edge.py`](https://github.com/accordbible/data/blob/main/scripts/audio/build_audio_hebrew_word_edge.py)
- **Speech Model:** Microsoft Edge TTS (`edge-tts`), voice `he-IL-AvriNeural`
- **Encoding:** `edge-tts` streams MP3 audio directly; each word/lexeme is written as its own `.mp3` file
- **Source Text:** The `Word` and `Lexeme` columns of the morphology table (books 1–39) in `morphology.sqlite`; unique words/lexemes are synthesized once into a cache and copied to each target position. Hebrew text is NFKC-normalized (with cantillation-mark fallback) before synthesis

## License

<a href="https://github.com/accordbible/MP3-Hebrew-BHSA">MP3-Hebrew-BHSA</a> © 2026 by <a href="https://github.com/accordbible">AccordBible</a> is licensed under <a href="https://creativecommons.org/licenses/by-nc-sa/4.0/">Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International</a><img src="https://mirrors.creativecommons.org/presskit/icons/cc.svg" alt="" style="max-width: 1em;max-height:1em;margin-left: .2em;"><img src="https://mirrors.creativecommons.org/presskit/icons/by.svg" alt="" style="max-width: 1em;max-height:1em;margin-left: .2em;"><img src="https://mirrors.creativecommons.org/presskit/icons/nc.svg" alt="" style="max-width: 1em;max-height:1em;margin-left: .2em;"><img src="https://mirrors.creativecommons.org/presskit/icons/sa.svg" alt="" style="max-width: 1em;max-height:1em;margin-left: .2em;">
