---
title: 'What is Ghostscript?'
description: "I accidentally found about Ghost Script via command line while working with Git commands."
pubDate: '2026-12-30'
heroImage: '../../images/ghostscript-logo.webp'
featured: true
---

I accidentally found about Ghost Script via command line while working with Git commands.

## What is Ghostscript?

Ghostscript is a command-line interpreter for **PostScript** and **PDF** files. It rasterizes documents, converts between formats, and compresses PDFs — all from the terminal.

It's the engine that powers countless print drivers, PDF libraries, and document pipelines you interact with daily but never see.

## What Can You Actually Do With It?

Here are the most common use cases:

### 1. Convert PDF to Images

```bash
gs -dNOPAUSE -dBATCH -sDEVICE=png16m -r300 -sOutputFile=page-%03d.png input.pdf
```

One command, and every page becomes a high-resolution PNG. No Adobe. No GUI.

### 2. Compress a Bloated PDF

```bash
gs -dNOPAUSE -dBATCH -sDEVICE=pdfwrite -dPDFSETTINGS=/ebook -sOutputFile=optimized.pdf input.pdf
```

Turn a 50 MB scan into a 5 MB ebook-quality PDF. The `/ebook` preset balances quality and size. Other presets: `/screen`, `/printer`, `/prepress`.

### 3. Merge PDFs

```bash
gs -dNOPAUSE -dBATCH -sDEVICE=pdfwrite -sOutputFile=merged.pdf a.pdf b.pdf c.pdf
```

### 4. Extract a Page Range as JPEG

```bash
gs -dNOPAUSE -dBATCH -sDEVICE=jpeg -r150 -dFirstPage=2 -dLastPage=5 -sOutputFile=slide-%d.jpg deck.pdf
```

## Why Does This Still Matter?

- **It's in your print stack.** Most Linux and macOS print drivers route through Ghostscript.
- **It's free and open-source** (AGPL with a commercial exception from Artifex Software).
- **It's scriptable.** Drop it into a cron job, a CI pipeline, or a Makefile.
- **It's been around since 1991** and is still actively maintained.

## The Honest Truth

If you're a developer, sysadmin, or just someone who's ever run `gs` in a terminal — you're in the minority. Most people who *benefit* from Ghostscript have never typed its name.

---

## So Here's My Question to You

Have you ever used Ghostscript directly in a daily task — automating a conversion, compressing a PDF before upload, building a print pipeline? Or has it been one of those tools you've **never even heard of**, despite it running silently under your feet?

Drop a comment: **daily driver, occasional utility, or "wait, what?"** on my social media accounts — I'm curious how far the "never heard of it" crowd actually is.