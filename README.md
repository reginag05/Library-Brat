# Library Brat Open Reader

A free reader for EPUB books that runs in your web browser. No account, no install, nothing to pay.

**Try it:** https://reginag05.github.io/Library-Brat/

## What it does

- **Open** any EPUB book that is not locked, and read it chapter by chapter.
- **Listen** to the book read aloud, with the paragraph being read marked on the page.
- **Show me**: highlight a word or short phrase to see real, openly licensed pictures of it, each credited to the person who made it.
- **Translate** a chapter with the translator built into your browser.

## Your books stay with you

The book you open is read inside your own browser. It is not uploaded anywhere.

Two things do go out over the internet:

- When you use Show me, the words you highlighted are sent to [Openverse](https://openverse.org/) to find pictures.
- The page loads its typefaces from Google Fonts and one small helper library (JSZip) from cdnjs.

## Where to find free books

[Project Gutenberg](https://www.gutenberg.org/) and [Standard Ebooks](https://standardebooks.org/) both offer thousands of classic books as free EPUB files.

## Status

This is an early version. Next on the list:

- One-tap translation on phones, using a free translator that lives inside the page
- Showing the pictures that are already inside a book

## How it is built

The whole reader is one file, `index.html`. There is no build step. Open the file in a browser and it works.

## License

MIT. See [LICENSE](LICENSE). You are free to use this, change it and build on it.
