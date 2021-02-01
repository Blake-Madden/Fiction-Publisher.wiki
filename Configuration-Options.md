Book projects can be configured in the **config.yml** file, which supports the following:

### Title & Author
```
title: Title of your book
title-latex: LaTeX-formatted title to use in PDF output (will override **title**)
title-html: HTML-formatted title to use in e-book output (will override **title**)
subtitle: Optional subtitle
subtitle-latex: LaTeX-formatted subtitle to use in PDF output (will override **subtitle**)
subtitle-html: HTML-formatted title to use in e-book output (will override **subtitle**)
author: Author Name
website: Author Website
```

### Book Info
```
type: Genre of your book
lang: A string value in BCP 47 format: http://tools.ietf.org/html/bcp47 (example: en-US)
date: YYYY-MM-DD
year: YYYY

publisher: Publisher of your book
rights: A single sentence regarding the licensing of your book

isbn: Optional ISBN of your print book
isbn-13: Optional 13 digit ISBN of your print book
epub-isbn: Optional ISBN of your epub

identifier:
    - scheme: UUID
      text: A unique UUID for your ebook
```

### Cover
```
cover-image: Source/images/YOUR-IMAGE.jpg
```

### Table of Contents
```
toc: `true` or `false` to include a table of contents for the chapters
toc-title: The title of the table of contents
```

### Copyright Page
```
copyright-page: The type of copyright page. Can be "commercial" or "creative-commons"

contributors:
    - designer: Who designed your book/cover
      artist: Who created the art of your book cover
      editor: Who edited your book

impression-line-years: 2-digit years for the book's printing (going from right-to-left). For example, "25 24 23 33 21"
impression-line-printings: Printing numbers (going from left-to-right). For example, "1 2 3 4 5"
```

### Page Formatting
```
top-margin: The top margin of the pages for PDF output (e.g., ".5in")
bottom-margin: The bottom margin of the pages for PDF output (e.g., ".5in")
inner-margin: The inner margin of the pages for PDF output (e.g., ".5in")
outer-margin: The outer margin of the pages for PDF output (e.g., ".5in")

chapter-heading: Format for chapter headings. Can be "romance-cursive," "romance-calligraphy," or "default."
fancy-chapter: A style from the [fncychap](https://www.ctan.org/pkg/fncychap) LaTeX package (will override chapter-heading)

scene-separator-latex: This will replace *** scene separators in PDF output
scene-separator-html: This will replace *** scene separators in ePub output

drop-cap-style: The drop cap still to use. Can be "default," "romance," "blockletter," or "none."
```

### Dedication Page
```
dedication: Optional dedication
```

### Colophon
```
colophon: true or false to include a colophon page in the PDF output
```


book1: 
    - title: Optional books to include on the title page
      link: If you include Amazon links here, they'll get linked in the Amazon version
book2:
    - title: Add a second book
      link: http://www.amazon.com/dp/B0090NFRY2
book3:
    - title: This handles up to 5 books
      link: http://www.amazon.com/dp/B00HE5I1BE
    
review:
    - amazon: https://www.amazon.com/review/create-review?asin=B007UIYEAW | Optional Amazon url to review your book.
```