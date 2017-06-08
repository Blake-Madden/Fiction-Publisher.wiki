# Requirements
I recommend using our [Dockerfile](https://github.com/chrisanthropic/Open-Publisher/wiki/How_to_use_with_docker) to build the Docker container since it'll have all the tools you need, but if you want to install everything locally Open-Publisher needs the following software and tools to installed in order to work:

## Ruby 2.x
Jekyll requires ruby so you'll need a working Ruby installation.

## Jekyll
[Jekyll](https://jekyllrb.com/) - a static site generator. For our purposes it is used to combine multiple markdown files into a single markdown file.

## Pandoc
[Pandoc](http://pandoc.org/) - converts _from_ many file formats _to_ many other file formats. For our purposes, it converts our markdown file to epub and pdf.

## Kindlegen
[KindleGen](https://www.amazon.com/gp/feature.html?docId=1000765211) - Amazon's free tool to create .mobi/kindle files. For our purposes it converts epub to mobi.

## LaTeX / TexLive
[LaTeX](https://www.latex-project.org/) - typesetting software that can output PDF files.

# Installation
## How to Use Docker (recommended)
`docker run -v $PWD/input:/Open-Publisher/Source -it ctarwater/open-publisher rake skel`

## How to Install Everything Locally
1. First, make sure you've read the [Requirements](/chrisanthropic/PlexInTheCloud/wiki/requirements) page.
2. Git clone the [Open-Publisher](https://github.com/chrisanthropic/Open-Publisher) repo.
  * `git clone https://github.com/chrisanthropic/Open-Publisher`
3. Install the required Ruby Gems.
Change into the repo you just cloned and run:
  * `bundle install --binstubs --path=vendor`

# Workflow
## Short Explanation

### new.sh
Creates the scaffolding required for each book.

### bind.sh
* Jekyll combines markdown files into a single file per format
* Pandoc the epub markdown files and coverts them to epub
* Kindlegen takes the Amazon epub and converts it to mobi
* Pandoc uses LaTeX to convert the pdf markdown files to pdf

        
## Long Explanation
### new.sh
Creates the scaffolding required for each book.

### bind.sh
* jekyll build
  * Jekyll looks inside Source
    * Any folder in Source that is not preceded by an underscore (_includes) is 'built'
  * Jekyll 'builds' everything inside Source/$BOOK-TITLE
    * Each file inside Source/$BOOK-TITLE simply tells Jekyll that we want that file built
    * The YAML front matter of a file tells Jekyll which layout to use when building the file
    * Jekyll looks for the layout and concatenates the individual files files defined inside that layout
    * Jekyll outputs the final result of each file into _site as an html file
* rename
  * changes the extension of all .html files in _site to .md (since that's what we want to input into Pandoc)
* Pandoc converts the markdown files to whatever formats we've told it to

# Structure
## SOURCE
This folder holds the files used by Jekyll to create our markdown files.

### Source/_includes
This folder contains the default 'common' files as well as a folder for every book you've added. You'll find two files inside every book folder; amazon.md and chapters.md. 

Chapters.md is where you'll paste your manuscript.

### Source/_layouts
This folder contains a folder for every book you've added, the files inside define what files to combine when creating each of our formats. The default layouts each combine the following files (in the following order) when creating our final markdown file for each format.

* **amazon.md**
  * Source/_includes/$BOOK-TITLE/amazon.md
    * file differs from chapters.md in that it adds `Source/_includes/amazon_review.md` directly after the contents of `chapters.md`
  * Source/_includes/magnet_tah.md
  * Source/_includes/bio.md
  * Source/_includes/bibliography.md
  * Source/_includes/license.md
* **epub.md**
  * Source/_includes/$BOOK-TITLE/chapters.md
  * Source/_includes/magnet_tah.md
  * Source/_includes/bio.md
  * Source/_includes/bibliography.md
  * Source/_includes/license.md
* **pdf.md**
  * Source/_includes/$BOOK-TITLE/chapters.md

### Source/$BOOK-TITLE
This folder defines what formats to create for each book and which layouts to use for each format.

### Source/images
This folder is used to hold any images, primarily I use it for book covers.

## _SITE
Jekyll creates this folder every time you run the `bind.sh` script. Inside you'll find the 'final' markdown files for each format that were created according to the files defined in _layouts. These are the files that we'll feed into Pandoc for conversion.

## BOOKS
This directory holds your finished books. Inside you'll find a folder for each book you've created, containing every format you've created for it.

## PANDOC
This directory holds stuff that Pandoc needs.

### Pandoc/css
This is the stylesheet used when creating epub and mobi/Amazon files.

### Pandoc/templates
This directory contains the custom templates Open-Publisher uses when converting files with Pandoc.

## MISC.
* bind.sh
  * A small bash script used to 'bind' your books.
* new.sh
  * A small bash script used to create the scaffolding Open-Publisher expects for new books.
* margins.sh
  * A mostly unused script I used to calculate margins.
* _config.yml
  * This file defines a couple things required by Jekyll.
