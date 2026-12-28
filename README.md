# Pali Sutta Audio

The source of the site at https://sutta-audio.github.io.

A single static page. `suttas.json` holds the titles and descriptions, `template.html` the page, and
`build.py` puts them together with the files in `audio/`.

```bash
python build.py --add ~/path/to/mn45_pli.m4b   # copy a finished audiobook in and rebuild
```

- A sutta appears once its audio is in `audio/`. To add a new one, first give it an entry in `suttas.json`.
- Commit `index.html` and the new `audio/*.m4a` file. Add a recording only once it has been listened to and approved: git keeps every version, and they all count toward the repo's size.
- All links are relative, so the site can move to another address. `audio_base` in `suttas.json`
  points the players at another host if the audio outgrows GitHub Pages (1 GB per site).
- `credits_html` in `suttas.json` is the voice credit in the footer. Name every voice model used.
- To preview, use a server that supports byte ranges (`npx serve`). Python's `http.server` does
  not, so skipping and chapters do nothing there.
- Font: Andika (SIL Open Font License, `fonts/LICENSE.txt`), made for easy reading and with every Pali letter.
