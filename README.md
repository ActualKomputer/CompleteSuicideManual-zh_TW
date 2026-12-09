# The Complete Suicide Manual, Tradtitional Chinese Translation 

This project is a complete markdown of the Traditional Chinese version of the Complete suicide manual. 

Since the Traditional Chinese version no longer avaliable, searching for it takes forever, this project is meant to make this read accessible to the ones who desires to read in Traditional Chinese.

The [English](English) and [English_epub](English_epub) folders in repository is identical to [CotardSyndrome/CompleteSuicideManual-En](https://github.com/CotardSyndrome/CompleteSuicideManual-En).

## How the book became this version

This book was published in Japanese, translated and re-published in Taiwan by Rena, translated to Simplified Chinese on the internet by [Yuri](https://github.com/YuriMiller), made into a markdown file and translated to English by [CotardSyndrome](https://github.com/CotardSyndrome) (by the way, wonderful work.), then translated again into Traditional Chinese.

Such a long path just to retrieve one of the translated versions. How Ironic.

## Preface from CotardSyndrome: The Complete Suicide Manual, English Translation 

English translation of "The Complete Suicide Manual", with annotations.

The translation is based on the Taiwanese edition, but occasionally I had to refer to the Japanese edition to fix mistakes. There are plenty of mistakes in the Taiwanese edition, but I think I have caught most of them.

This project is released under `CC0 1.0 Universal` license.

## How to read

First, clone the repo by `git clone https://github.com/CotardSyndrome/CompleteSuicideManual-En.git`.

For the markdown version, start reading at the [contents page](English/contents.md).

For the rich `html` version, open `English/_build/html/index.html` in your browser.

For the simple one-file `html` version, open `English_epub/The%20Complete%20Suicide%20Manual.html`.

For the `epub` version, open `English_epub/The%20Complete%20Suicide%20Manual.epub`. But be warned! The book contains tables, and some ebook readers (especially [SumatraPDF](https://github.com/sumatrapdfreader/sumatrapdf/issues/2272)) may render them incorrectly. To check that it is being rendered correctly, flip through Chapter 1 and see if there are tables in English text. The Japanese tables are of course rendered, because they are images. You should see a form at the start of Chapter 1 that looks like this:

| | |
| --- | --- |
| Pain | －－－－－ |
| Trouble | ▼▼▼▼▼ |
| Ugliness | ▼▽▽▽▽ |

There is no `pdf` version, because some of the wider images and tables always get cut off.

The Chinese version is in [Chinese](Chinese) folder.

The Japanese version is available by searching for "完全自殺マニュアル" in various ebook piracy websites, such as Library Genesis, Anna's Archive, etc.

## How to compile

In order to compile the rich `html` version of the book, you should install JupyterBook, then remove all the tags like `{#chapter_3}`, since otherwise they will show up in the end result. You can do it by running the regex replacement ` \{#.*\}` in `English\*.md`. After that, run `jupyter-book build .` in `English`.

In order to compile the basic `html` version and the `epub` version of the book, you should install Pandoc, copy the `img` folder into `pandoc` folder, then run `epub.sh` inside `English_epub` folder.

Notice that the `epub` version and the rich `html` versions of the book has slightly different markdown. Specifically, the `epub` version can't handle `{tableofcontents}` correctly, so that's removed. Sure, there must be a DRY-er way to do this, but I can't be bothered. Compatibility issues between even very basic document structures, somehow after all those years, are still unsolved.

As for the `pdf` version, I gave up after the `pdf` simply refused to fit the images to the page width, and insisted on cutting some of the images off if they are too wide.

## Changelog
 
2025-03-13: To celebrate the anniversary, I created a basic `html` version and an `epub` version, and fixed some minor typos. I also released this project under CC0 license, to promote open access.
