# eBook → Anki Vocabulary Builder

A local Python app with a [NiceGUI](https://nicegui.io) web interface that turns an
eBook into new vocabulary flashcards for Anki.

Pipeline:

1. **Read** the eBook — `.pdf` (pypdf), `.epub` (ebooklib), or plain `.txt`.
2. **Tokenize + lemmatize** with spaCy — "running", "ran", "runs" all count as `run`.
3. **Count** lemma frequencies (`collections.Counter`).
4. **Check Anki** via the [AnkiConnect](https://ankiweb.net/shared/info/2055492159)
   add-on — lemmas whose front field already exists in your deck are removed from
   the list. **Save missing lemmas** downloads the remaining sorted list as `.txt`.
5. **Translate** the remaining missing words (Google Translate via
   `deep-translator`, free; or DeepL with your API key).
6. **Add** them to Anki as flashcards, or export them as CSV.

## Setup

```bash
pip install -r requirements.txt
python -m spacy download en_core_web_sm   # optional: the GUI can download models too
```

The app starts fine **without** any spaCy model installed — models are loaded
lazily, only when you press *Analyze*. In the GUI (section **Analysis**) you
can pick any installed model or type a model name (e.g. `fr_core_news_sm` for
French, `de_core_news_sm` for German) and press **Download model** to install it
(`python -m spacy download <model>` runs in the background), then **Refresh
models** to see it. If the selected model is missing, Analyze shows a warning
instead of crashing.

## Run

```bash
python app.py
```

Then open http://127.0.0.1:8080 in your browser.

## Debugging

- The UI has a **Log** panel (expand it at the bottom) — upload starts, extraction
  results, model downloads and all errors (with tracebacks) are logged there.
- Run `python app.py` from a terminal to see full tracebacks in the console.
- After an upload, the line under the upload button shows either
  `Loaded: <file> (<KB>, <chars>)` or `Failed to load <file> — see Log`.
- If an eBook fails to load, the log shows the exact parser error. epub files are
  parsed by reading the OPF spine directly (epub2/epub3, no NCX needed), with
  ebooklib as a fallback; PDFs use pypdf (scanned/image-only PDFs yield no text).
- `python tests_smoke.py` runs the end-to-end smoke tests (reader incl. an
  epub3-without-NCX fixture, analyzer, translator logic, and the Anki flow against
  a fake AnkiConnect server).

## Anki setup

- Install the **AnkiConnect** add-on in Anki (Tools → Add-ons → Get Add-ons → code `2055492159`), then restart Anki.
- Anki must be running while you use steps 3–4. The app talks to AnkiConnect at
  `http://localhost:8765` from the Python backend, so no browser CORS config is needed.
- In the app, pick your deck, note model (e.g. `Basic`), and which fields hold the
  word and the translation (defaults: `Front` / `Back`). The **2 · Check Anki** step
  searches only the selected deck (leave the deck empty to search all decks).
  HTML in the front field is stripped before comparing, so decks whose front is a
  template like `<div class="word">le</div>…` are matched correctly.

## Usage

1. Upload an eBook (.pdf / .epub / .txt).
2. Adjust analysis options (drop proper nouns, min frequency, max words).
3. Choose source/target language and translation provider.
4. Press **1 · Analyze eBook**, then **2 · Check Anki** (words already in your deck
   are removed from the list), optionally **Save missing lemmas** to download the
   sorted missing list, then **3 · Translate**, then **4 · Add new to Anki** —
   or just **Run all**.
5. **Export CSV** downloads the final list of new words with counts and translations.

## Project layout

```
app.py               NiceGUI user interface
core/reader.py       eBook text extraction (.pdf / .epub / .txt)
core/analyzer.py     spaCy tokenization, lemmatization, frequency counting
core/translator.py   translation backends (Google free / DeepL)
core/anki.py         async AnkiConnect client (find, check, add notes)
```

## Notes

- The free Google provider uses the unofficial endpoint behind `deep-translator` and
  may rate-limit on very large word lists; the app retries and continues on errors.
  For production-quality translation, use the `deepl` provider with your API key.
- Lemmatization uses the spaCy model selected in the GUI (default
  `en_core_web_sm`). For other source languages, download the matching model in
  the GUI — e.g. `fr_core_news_sm` for French — and set the source language
  accordingly. Model names follow the pattern `<lang>_core_news_sm`.
