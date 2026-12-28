# NLP

Natural language processing: how human language is handled **by the product**: separating words, search, word forms, sorting, recognizing languages, spelling. Texts and formats of the interface: `main/i18n-l10n`. AI models: `main/ai`.

| Section | Content |
|---|---|
| *Principles*, *Standards* | What always applies |
| *Steps of processing* | From raw text to a search index |
| *Libraries* | Browser, server, mobile, databases |
| *Languages without a ready library* | Order of approaches, example Amharic |
| *Languages* | 116 languages with tools and special features |
| *Tests* | What must be proven for each language |

Read only the parts for the languages of the project (`main/i18n-l10n`, *Languages*). State of the libraries: December 2026. Check version, maintenance and licence before use (`main/build-logic`, *Versions*; `business/legal`, *Licenses*).

## Principles

- **NEVER** assume that words are separated by spaces, that one character is one code point, that every script has capitals, or that rules for English apply elsewhere.
- **The original text is stored unchanged.** Normalized, shortened and separated forms are additional, only for search and comparison, and can be created again at any time.
- **Index and query use exactly the same steps** in the same version. After a change of library, dictionary or rules, the index is built again.
- The language is a property of each text, not of the application. Take it from the user or the data first; recognition is only a guess, unreliable below about 20 characters and for related languages. Mixed texts are normal.
- Ready solution first (`coding/generated-code`): platform (ICU), then established library, then own rules.
- **Own rules for a language are in its own file** (`main/i18n-l10n`, *Adding a language*).
- Choose the simplest sufficient way: normalizing and separating are often enough for search. Lemmas, models and vectors only if a measurement shows a benefit.

## Standards

**MUST:**

| Topic | Standard |
|---|---|
| Characters | Unicode, always UTF-8 |
| Equal forms of a character | [UAX 15](https://www.unicode.org/reports/tr15/): NFC for storing and exchange; NFKC only for search and comparison, because it loses differences |
| Borders of characters, words, sentences | [UAX 29](https://www.unicode.org/reports/tr29/); line breaks [UAX 14](https://www.unicode.org/reports/tr14/) |
| Direction of writing | [UAX 9](https://www.unicode.org/reports/tr9/); in HTML `dir="auto"` or `<bdi>` for foreign text |
| Sorting | [UTS 10](https://www.unicode.org/reports/tr10/) with the rules of the language from CLDR |
| Similar looking characters, deception | [UTS 39](https://www.unicode.org/reports/tr39/) for names, addresses and accounts |
| Names of languages and scripts | BCP 47 with ISO 15924, for example `sr-Latn`, `zh-Hant` |
| Plurals, formats, names | [CLDR](https://cldr.unicode.org/) |

## Steps of processing

1. **Read** as UTF-8 and refuse invalid bytes. Convert old encodings (for example Zawgyi, TSCII, Windows-1256) before everything else.
2. **Clean:** remove control characters. Joiners (U+200C, U+200D) are kept: some languages need them.
3. **Normalize:** NFC for the stored text; for search NFKC, `casefold` and the rules of the language.
4. **Recognize** language and script, if unknown.
5. **Separate** into sentences and words.
6. **Reduce** word forms: *stemming* cuts endings by rule and is quick; *lemmas* give the dictionary form and are better for languages with many forms.
7. **Stop words** are normally kept, because phrases such as names need them; modern ranking (BM25) already gives them little weight.
8. **Search additions:** second field without accents, synonyms, typing errors (n-grams, edit distance), input in Latin letters (transliteration), vectors for search by meaning.

Limits for length and time apply to every step, because foreign texts can be very long and patterns very slow (`security/security`, *Input*).

## Libraries

### By environment

| Environment | On board | Established libraries |
|---|---|---|
| **Browser** | `Intl.Segmenter`, `Intl.Collator`, `Intl.PluralRules`, `Intl.DisplayNames`, `String.normalize`, `\p{…}` with the flag `v` or `u` | Search: MiniSearch, FlexSearch, Orama, Lunr with lunr-languages. Line breaks for Japanese, Chinese, Thai: BudouX. Models: Transformers.js |
| **JavaScript, TypeScript on the server** | As in the browser, Node.js contains all languages of ICU | natural, wink-nlp (English), compromise (English), `@node-rs/jieba` (Chinese), Lindera (Japanese, Korean, Chinese), opencc-js, pinyin-pro, wanakana, franc or tinyld (recognition), nspell |
| **PHP** | Extension `intl`: `IntlBreakIterator`, `Normalizer`, `Collator`, `Transliterator`, `grapheme_*`; `mbstring` | symfony/string, wamania/php-stemmer, TNTSearch or Loupe (search without a server), efficient-language-detector or patrickschur/language-detection, jieba-php, Transformers PHP |
| **Python** | `unicodedata`, `str.casefold`; no separation of words by language | PyICU, regex, spaCy, Stanza, NLTK, snowballstemmer, simplemma, Lingua (recognition), RapidFuzz, sentence-transformers; per language: table *Languages* |
| **Kotlin, Java on the server** | `java.text.Normalizer`, `Collator`, `BreakIterator` (fewer languages than ICU) | ICU4J, Apache Lucene (analyzers), Apache OpenNLP, Lingua, Sudachi, HanLP, Zemberek, LanguageTool (checking of texts), Stanford CoreNLP (GPL) |
| **Android** | `android.icu` (from API 24): `BreakIterator`, `Normalizer2`, `Collator`, `Transliterator` (from API 29) | ML Kit (recognition, translation on the device), ONNX Runtime or LiteRT for small models |
| **iOS** | Framework *Natural Language* (`NLTokenizer`, `NLTagger`, `NLLanguageRecognizer`), `String` counts by grapheme, `StringTransform` | ONNX Runtime, Core ML |
| **Kotlin Multiplatform, React Native, Flutter** | Common code has no separation of words by language: call the functions of each platform, or let the server do it | The same tests on all platforms, because versions of ICU differ |

- **Browser and app:** load dictionaries and models only for the language used, with a stated maximum size. Large dictionaries and lemmas belong on the server.
- **The device and the server separate differently.** If both write into one index or compare results, one of them decides.
- Texts for processing by foreign services: `security/privacy`.
- Do not start new work with libraries that receive no more updates. In December 2026 these included kuromoji for JavaScript, pkuseg (use spacy-pkuseg) and TinySegmenter; jieba for Python is widely used, but its last version is from 2020.

### Databases and search engines

| System | Languages | Without spaces between words |
|---|---|---|
| **PostgreSQL** | Full-text search with Snowball stemmers (`\dF` shows them); `unaccent`; ICU collations | The built-in parser does not separate them. **PGroonga** (all languages), `pg_bigm`, zhparser (Chinese). `pg_trgm` for typing errors, weak for one or two characters |
| **MySQL** | Full-text search without stemming | Built-in **ngram parser** for Chinese, Japanese, Korean; MeCab parser for Japanese |
| **MariaDB** | Full-text search without stemming | Storage engine **Mroonga**, delivered with the source. The parsers of MySQL are not a given here: check the version |
| **Mroonga, Groonga, PGroonga** | All languages by n-grams: `TokenBigram` and `TokenNgram` | `TokenMecab` for Japanese words. N-grams find everything but also wrong parts of words; a dictionary is more exact but does not find unknown words |
| **SQLite** (also on mobile) | FTS5: `unicode61`, `porter` (English) | FTS5 `trigram`, only for queries of at least three characters; otherwise store text separated in advance. Check at the start whether FTS5 exists on the device |
| **Elasticsearch, OpenSearch** | Analyzers for about 35 languages | Plugins for ICU, Kuromoji, Nori, Smart Chinese; `cjk` with bigrams |
| **Meilisearch** | Automatic recognition | Own separation for Chinese, Japanese, Korean, Thai, Khmer |
| **Typesense** | Setting `locale` per field | Uses ICU |

- One field per language, or one index per language. Not one stemmer for everything.
- Licences differ and some limit commercial use: check them (`business/legal`, *Licenses*).

## Languages without a ready library

Take the first step that reaches the goal in the test:

1. **Platform:** ICU separates every script by general rules, and Chinese, Japanese, Thai, Lao, Khmer and Burmese with a dictionary.
2. **Normalize:** a small table with equal letters, signs and digits. Small effort, often the largest effect.
3. **N-grams of characters:** pairs for scripts with many characters, three to five for alphabets. Works for every language without a dictionary, for search and typing errors.
4. **Special library** for the language, also from universities. Check licence, maintenance and safety; a program in another language runs as a separate service.
5. **Own light stemmer:** a list of frequent prefixes and suffixes, a minimum length for the rest, a list of exceptions. Better to remove too little than too much.
6. **Dictionaries** of Hunspell or Wiktionary. Their licences are often GPL or CC BY-SA.
7. **Multilingual models** for vectors and recognition of names. A model that "supports" a language can still be weak in it: measure. Some, such as NLLB, are not for commercial use.
8. **Language model** (`main/ai`) for rare, difficult tasks. Texts in scripts other than Latin often need more tokens and cost more.

- A tool for a related language is used only after a test, never on suspicion.
- A native speaker checks rules and examples. Until then the language is marked as unchecked.
- Sources for further tools: [Universal Dependencies](https://universaldependencies.org/), [AI4Bharat](https://github.com/AI4Bharat/indicnlp_catalog) (India), [Masakhane](https://github.com/masakhane-io) (Africa).

### Example: Amharic

No stemmer in Snowball, Lucene, spaCy or Stanza. Own processing for search:

1. NFC. Separate at spaces **and** at `፡` (between words); `።`, `፣`, `፤`, `፥`, `፦`, `፧` are punctuation. ICU does this.
2. **Unify letters with the same sound,** all seven forms each: `ሐ`, `ኀ`, `ኸ` → `ሀ`; `ሠ` → `ሰ`; `ዐ` → `አ`; `ፀ` → `ጸ`. Then also the first and fourth form of two rows: `ሃ` → `ሀ`, `ኣ` → `አ`. Without this second step `ዓለም` and `አለም` stay different.
3. Unify forms with a labial mark, for example `ቷ` and `ቱዋ`, by a table.
4. Numbers: Ethiopic digits (`፩`, `፪`) and the Ethiopic calendar are separate conversions.
5. Reduce words: remove frequent prefixes (`የ`, `በ`, `ለ`, `ከ`, `እንደ`, `ስለ`) and suffixes (`ን`, `ዎች`, `ኦች`) only if at least two characters remain. Because plural and other endings change the last character, compare in consonants and vowels. For exact analysis: HornMorpho (Python, GPL 3).
6. In addition n-grams of two or three characters, and input in Latin letters (`selam` → `ሰላም`).

These rules are **only for search:** the original stays, because the letters distinguish meanings in writing. They do not apply to Tigrinya.

## Languages

116 widespread languages, chosen by number of speakers and by use as an official language. This is not a ranking.

Tools: **S** Snowball stemmer, **L** Lucene analyzer (also for Elasticsearch and OpenSearch, partly as a plugin), **P** trained spaCy pipeline, **T** Stanza, **M** simplemma (lemmas), **–** none of them: *Languages without a ready library*.

Snowball exists for all environments, but older copies in databases and packages contain fewer languages: check the installed version.

### Latin script, Europe

Words separated by spaces. Lower case, stemming or lemmas, accents folded in a second search field only.

| Language | Tag | Tools | Special features |
|---|---|---|---|
| English | `en` | S, L, P, T, M | Irregular forms: lemmas are better than stems |
| Spanish | `es` | S, L, P, T, M | `ñ` is a letter of its own, not an `n` with an accent |
| French | `fr` | S, L, P, T, M | Elision: separate `l'`, `d'`, `qu'` |
| Portuguese | `pt` | S, L, P, T, M | Differences between Brazil and Portugal |
| German | `de` | S, L, P, T, M | Split compound words; `ß` = `ss`, `ä` = `ae` as a second form |
| Italian | `it` | S, L, P, T, M | Elision: `l'`, `dell'` |
| Polish | `pl` | S, L, P, T, M | Many cases: lemmas are better than stems |
| Dutch | `nl` | S, L, P, T, M | Split compound words; `ij` |
| Romanian | `ro` | S, L, P, T, M | `ș`, `ț` also occur with a cedilla (`ş`, `ţ`): unify |
| Czech | `cs` | S, L, T, M | Many cases; people often search without accents |
| Hungarian | `hu` | S, L, T, M | Many endings one after another; compound words |
| Swedish | `sv` | S, L, P, T, M | Compound words; `å`, `ä`, `ö` sort at the end |
| Danish | `da` | S, L, P, T, M | Compound words; `æ`, `ø`, `å` sort at the end |
| Norwegian | `nb` | S, L, P, T, M | Two written forms, `nb` and `nn`; compound words |
| Finnish | `fi` | S, L, P, T, M | Many cases, changing stems, compound words: lemmas |
| Slovak | `sk` | T, M | Many cases; dictionary of Hunspell as a further source |
| Croatian | `hr` | P, T, M | With Bosnian `bs`; close to Serbian in Latin script |
| Slovenian | `sl` | P, T, M | Has a dual: plural rules of CLDR |
| Albanian | `sq` | L, T, M | `ë` is often written as `e` |
| Lithuanian | `lt` | S, L, P, T, M | Many cases; special rules for the dot when changing case |
| Latvian | `lv` | L, T, M | Many cases; long vowels often written without a mark |
| Estonian | `et` | S, L, T, M | Many cases, compound words |
| Catalan | `ca` | S, L, P, T, M | `l·l` with a raised dot; elision |
| Haitian Creole | `ht` | T | Few word forms: search without stemming is usually enough |

### Latin script, Turkic languages

Endings follow one another, so a word has thousands of forms. **NEVER** change case without the language: `I`/`ı` and `İ`/`i` are different letters in Turkish and Azerbaijani.

| Language | Tag | Tools | Special features |
|---|---|---|---|
| Turkish | `tr` | S, L, T, M | Zemberek (JVM) or Zeyrek (Python) for analysis |
| Azerbaijani | `az` | L | `ə`; Cyrillic and Arabic script also occur |
| Uzbek | `uz` | T | Two scripts: Latin and Cyrillic; several signs for the apostrophe in `oʻ`, `gʻ`: unify |
| Turkmen | `tk` | – | Hunspell dictionary; own rules for endings |

### Latin script, Asia

Mostly prefixes, suffixes and doubled words (`anak-anak`).

| Language | Tag | Tools | Special features |
|---|---|---|---|
| Indonesian | `id` | S, L, T, M | Prefixes and suffixes: Sastrawi (PHP, Python) as a further library |
| Malay | `ms` | M | Python: Malaya; Arabic script (Jawi) also occurs |
| Javanese | `jv` | – | Own script also occurs, without spaces |
| Sundanese | `su` | – | Own script also occurs |
| Madurese | `mad` | – | Character n-grams |
| Minangkabau | `min` | – | Close to Indonesian: test whether its stemmer helps |
| Filipino (Tagalog) | `tl` | M | Tag `fil` in CLDR; syllables inserted inside the word: lemmas |
| Cebuano | `ceb` | – | As Tagalog, own word list |
| Ilocano | `ilo` | – | Character n-grams, own word list |
| Hiligaynon | `hil` | – | Character n-grams, own word list |
| Vietnamese | `vi` | T | Spaces separate **syllables**, not words. Python: Underthesea; otherwise pairs of syllables. Tone marks occur in two places and two encodings: NFC, and one rule for the place |

### Latin script, Africa

Often no stemmer. Tone marks and special letters are left out in everyday writing: search both forms.

| Language | Tag | Tools | Special features |
|---|---|---|---|
| Swahili | `sw` | M | Prefixes carry number and class; lemmas |
| Hausa | `ha` | – | `ɓ`, `ɗ`, `ƙ` also written as `b`, `d`, `k`; Arabic script (Ajami) also occurs |
| Yoruba | `yo` | – | Tones and dots below decide the meaning: keep in the text, fold only for search |
| Igbo | `ig` | – | Dots below (`ị`, `ọ`, `ụ`); prefixes |
| Fula | `ff` | – | Changing first letters; Latin and Adlam script (right-to-left) |
| Oromo | `om` | – | HornMorpho (Python); doubled letters matter |
| Somali | `so` | – | Many endings; doubled letters matter |
| Zulu | `zu` | – | Long words of several parts: character n-grams |
| Xhosa | `xh` | – | As Zulu |
| Afrikaans | `af` | T | Compound words; `'n` is a word |
| Shona | `sn` | – | Prefixes: character n-grams |
| Kinyarwanda | `rw` | – | Prefixes; close to Kirundi |
| Kirundi | `rn` | – | As Kinyarwanda |
| Chichewa | `ny` | – | Prefixes: character n-grams |
| Luganda | `lg` | – | Prefixes: character n-grams |
| Lingala | `ln` | – | Tone marks are often left out |
| Akan | `ak` | – | `ɛ`, `ɔ` also written as `e`, `o` |
| Wolof | `wo` | T | Arabic script also occurs |
| Bambara | `bm` | – | `ɛ`, `ɔ`, `ɲ`, `ŋ`; N'Ko script (right-to-left) also occurs |
| Malagasy | `mg` | – | Prefixes, suffixes and doubled words |
| Sesotho | `st` | S | Stemmer of Snowball only in recent versions |
| Setswana | `tn` | – | Written in separate parts: search for phrases |
| Nigerian Pidgin | `pcm` | T | No fixed spelling: tolerant search |

### Latin script, America

Long words of many parts.

| Language | Tag | Tools | Special features |
|---|---|---|---|
| Quechua | `qu` | – | A group of languages with different spellings: state which one |
| Guarani | `gn` | – | Nasal marks; `ʼ` is a letter with several signs: unify |

### Cyrillic script

Words separated by spaces, many forms. Latin letters that look the same are a common fault and a means of deception.

| Language | Tag | Tools | Special features |
|---|---|---|---|
| Russian | `ru` | S, L, P, T, M | `ё` = `е` for search; lemmas: pymorphy3 (Python) |
| Ukrainian | `uk` | S, L, P, T, M | `ґ`, `і`, `ї`, apostrophe with several signs; lemmas: pymorphy3 |
| Belarusian | `be` | T | Two spellings; Latin script also occurs |
| Bulgarian | `bg` | L, T, M | Article attached to the end of the word |
| Serbian | `sr` | S, L, T, M | Cyrillic **and** Latin: convert to one for search |
| Macedonian | `mk` | P, M | Article attached to the end of the word |
| Kazakh | `kk` | T | Cyrillic, moving to Latin; Arabic script in China |
| Kyrgyz | `ky` | T | Endings follow one another |
| Tajik | `tg` | – | Close to Persian, but in Cyrillic |
| Tatar | `tt` | – | Endings follow one another; Latin script also occurs |
| Mongolian | `mn` | – | Cyrillic; traditional script is written from top to bottom |

### Greek, Armenian, Georgian

Scripts of their own, words separated by spaces.

| Language | Tag | Tools | Special features |
|---|---|---|---|
| Greek | `el` | S, L, P, T, M | `ς` at the end = `σ`; accents disappear in capitals |
| Armenian | `hy` | S, L, T, M | Ligature `և`; own punctuation; Western form `hyw` |
| Georgian | `ka` | T, M | Usually no capitals: do not change case for display |

### Arabic and Hebrew script

Right-to-left. For search: remove vowel signs and the lengthening line (tatweel), unify variants of letters and digits. Short vowels are normally not written, so one form has several meanings.

| Language | Tag | Tools | Special features |
|---|---|---|---|
| Arabic | `ar` | S, L, T, M | Unify `أإآ`→`ا`, `ى`→`ي`, `ة`→`ه`; separate attached article and pronouns. Python: CAMeL Tools, Farasa. Dialects differ strongly |
| Persian | `fa` | S, L, T, M | Arabic `ي`, `ك` → Persian `ی`, `ک`; the zero-width non-joiner (U+200C) belongs to the word. Python: Hazm |
| Urdu | `ur` | T | Own forms of `ہ`, `ی`, `ے`; space is often missing or wrong |
| Pashto | `ps` | – | Own letters; several forms of `ی` |
| Kurdish, Central | `ckb` | L, T | Vowels are written; Northern Kurdish `kmr` uses Latin script |
| Sindhi | `sd` | T | 52 letters: do not reduce them to Arabic ones; Devanagari in India |
| Uyghur | `ug` | T | Vowels are written; endings follow one another |
| Punjabi, Western | `pnb` | – | Rules of Urdu; the other script is Gurmukhi (`pa`) |
| Hebrew | `he` | T, M | Attached prefixes, vowel points removed; spelling with and without vowel letters |

### Indian scripts

Combined characters: count and cut only by grapheme. NFC, unify the nukta, remove unnecessary joiners (U+200C, U+200D) only where the meaning stays the same. Own digits. Python: Indic NLP Library for normalizing and separating.

| Language | Tag | Tools | Special features |
|---|---|---|---|
| Hindi | `hi` | S, L, T, M | Devanagari; often mixed with English and typed in Latin letters |
| Bengali | `bn` | L | Two encodings of `য়`, `ড়`, `ঢ়`: unify |
| Marathi | `mr` | T | Devanagari, but other endings than Hindi |
| Telugu | `te` | L, T | Long joined words |
| Tamil | `ta` | S, L, T | Endings follow one another; words are joined |
| Gujarati | `gu` | – | Script without upper line |
| Kannada | `kn` | – | Long joined words |
| Malayalam | `ml` | M | Very long words; two encodings of the final consonants (chillu): unify |
| Punjabi | `pa` | T | Gurmukhi; also Arabic script (`pnb`) |
| Odia | `or` | T | Tag `or`; few tools |
| Assamese | `as` | T | Bengali script with letters of its own (`ৰ`, `ৱ`) |
| Nepali | `ne` | S, L | Devanagari; postpositions attached to the word |
| Sinhala | `si` | – | Joiner U+200D is needed for correct display: keep it in the text |
| Bhojpuri | `bho` | – | Devanagari; tools for Hindi only after a test |
| Maithili | `mai` | – | As Bhojpuri |
| Magahi | `mag` | – | As Bhojpuri |
| Santali | `sat` | – | Ol Chiki script; also others |
| Kashmiri | `ks` | – | Arabic script and Devanagari |

### Without spaces between words

Separation needs a dictionary or a model; as a simple alternative, pairs of characters (bigrams).

| Language | Tag | Tools | Special features |
|---|---|---|---|
| Chinese (Mandarin) | `zh` | L, P, T | Simplified and traditional: convert with OpenCC; word separation: jieba; pinyin for input. Bigrams give good search |
| Cantonese | `yue` | – | Characters of its own, which dictionaries for Mandarin separate wrongly: bigrams or own dictionary |
| Japanese | `ja` | L, P, T | Three scripts and Latin; NFKC for half and full width. MeCab, Sudachi, Kuromoji, Lindera; BudouX for line breaks |
| Thai | `th` | L, T | ICU dictionary; Python: PyThaiNLP. Order of vowel and tone signs: unify |
| Lao | `lo` | – | ICU dictionary; Python: LaoNLP |
| Khmer | `km` | – | ICU dictionary; Python: khmer-nltk. Order of the signs: unify |
| Burmese | `my` | T | ICU dictionary. Old texts use the Zawgyi encoding: recognize and convert to Unicode **first** |

### Other separation of words

| Language | Tag | Tools | Special features |
|---|---|---|---|
| Korean | `ko` | L, P, T | Spaces separate groups with attached particles: Nori (JVM), Kiwi (Python), MeCab-ko; otherwise bigrams. NFC, because some systems store separate letters |
| Tibetan | `bo` | – | The dot `་` separates **syllables**, not words. Python: Botok; otherwise pairs of syllables |
| Amharic | `am` | – | Ethiopic script, see *Example: Amharic* |
| Tigrinya | `ti` | – | Ethiopic script. **Not** the letter rules of Amharic: `ሐ`, `ዐ`, `ኸ` are sounds of their own. HornMorpho |

## Tests

For each supported language, with texts checked by a native speaker (`main/qa`):

- Separation of words, search with different word forms, with and without accents or vowel signs, in every script used, with typing errors.
- The same text in different encodings (NFC, NFD) gives the same result; index and query give the same parts.
- Length, cutting and moving the cursor by grapheme, also with emojis and combined characters.
- Sorting compared with a list from the language, and upper and lower case with the language set (`tr`, `az`, `lt`, `el`).
- Mixed languages and directions, empty, very long and invalid text.
- **Quality of search:** a list of real queries with expected results, measured before and after every change (`main/ai`, *Evaluation*).
