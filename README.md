# Document Reader (Bangla ⇄ English)

Take a photo of an ID card or birth certificate. The site reads the text, shows every line in **Bangla and English**, and lets you copy each one separately. Name, father's name and mother's name are pulled out into their own boxes.

Free and open source. No Claude, no API key, no server. Everything runs in the browser.

## How it works

- **OCR:** [Tesseract.js](https://github.com/naptha/tesseract.js) with Bangla (`ben`) and English (`eng`) models.
- **Translation:** free [MyMemory](https://mymemory.translated.net) API (only the text is sent, never the image). Daily limit is about 5,000 characters per visitor IP.
- **Names Bangla → English:** a built-in approximate transliteration table (`index.html`). Always double-check spelling.
- **Privacy:** images stay on your device.

## Host on GitHub Pages (free)

1. Create a GitHub account and click **New repository** (e.g. `doc-reader`, Public).
2. Click **uploading an existing file** and upload `index.html` and `README.md`. Commit.
3. Go to **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**, branch `main`, folder `/ (root)`, then Save.
5. After a minute your site is live at `https://YOUR-USERNAME.github.io/doc-reader/`.

Camera capture needs HTTPS. GitHub Pages provides it.

## Tips for better results

- Hold the card flat, in good light, filling the frame, without glare.
- OCR on Bangla is imperfect. Every box is editable, so fix mistakes before copying.
- If a name/father/mother box is empty, the label was not recognised. Copy it from "All lines" instead.

## License

MIT. Use and change freely.
