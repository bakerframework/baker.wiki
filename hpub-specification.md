HPub Specification 1.0.1 [2011-11-21]
=====================================

### **1. Abstract**

The HPub (HTML Publication) standard is a file format designed to release rich content books in a simple and manageable package.

### **2. The principles**

We want a digital publishing format that:

1. Allows great designs
2. Allows both pixel-perfect and flexible reflowable publications
3. Is simple for authors
4. Is simple for parsers

### **3. The Spec**

1. An HPub publication is a normal **.zip** file with **&amp;quot;.hpub&amp;quot;** extension. You can have a non-zipped HPub.
2. The content format _must_ be **HTML5**.
3. It _must_ contain a file &amp;quot;book.json&amp;quot;, lowercase, following the HPub specifications below.
4. All the assets (CSS, images, JS, ...) _should_ be included in the package and referenced relatively from the HTML5 files.
5. Optionally it should include index.html that will be used as navigation.

### **4. book.json**

The file book.json _must_ be a properly formatted [JSON](http://www.json.org/) file.

An example of the minimal form:
```
{
  "title": "The Study in Scarlet",
  "author": "Arthur Conan Doyle",
  "url": "book://bakerframework.com/books/arthurconandoyle-thestudyinscarlet",
  
  "contents": [
    "Article-Lorem.html",
    "Article-Ipsum.html",
    "Article-Gaium.html",
    "Article-Sit.html",
    "Article-Amet.html"
  ]
}
```

An example of the full form:
```
{
  "hpub": 1,
  "title": "The Study in Scarlet",
  "author": ["Arthur Conan Doyle"],
  "creator": ["D. Casali", "M. Colombo", "A. Morandi", "F. Fortes"],
  "publisher": "Baker Pubs",
  "date": "2011-08-23",
  "url": "book://bakerframework.com/books/arthurconandoyle-thestudyinscarlet",
  "cover": "assets/study-in-scarlet.png",
  
  "orientation": "both",
  "zoomable": false,
  
  "-baker-background": "#000000",
  "-baker-vertical-bounce": true,
  "-baker-index-bounce": true,
  "-baker-index-height": 150,
  "-baker-media-autoplay": true,

  "-treesaver-loopArticles": "true",
  
  "contents": [
    "Book Cover.html",
    "Book Index.html",
    {
        "url": "Front-Article.html",
        "title": "The Wonders of Hpub",
        "author": "The community"
    },
    "Part1-01.html",
    "Part1-02.html",
    "Part1-03.html",
    "Part1-04.html",
    "Part1-05.html",
    "Part1-06.html",
    "Part1-07.html",
    "Part2-01.html",
    "Part2-02.html",
    "Part2-03.html",
    "Part2-04.html",
    "Part2-05.html",
    "Part2-06.html",
    "Part2-07.html",
    "Colophon.html"
  ]
}
```

Required parameters:


* **title** (_string_): Title of the publication
* **author** (_string|array_): Author of the publication. Use an array when more than one author is required, in the defined order.
 * If _array_, each item should be a _string_ containing the name of the author.
* **url** (_string_): Unique identifier of the publication, using the [book:// protocol](https://github.com/Simbul/baker/wiki/Book-protocol).
* **content** (_array_): List of all the pages contained in the publication, in the correct visualization order. Each item should be either a _string_ containing the filename or a file _hash_.
 * If file _hash_, it _must_ have at least the &amp;quot;url&amp;quot; item, pointing to the file.

Optional parameters:

* **hpub** (_number_, default: 1): Version of the HPub specification.
* **creator** (_string|array_): Creator of the publication. Person that edited and prepared the digital publication itself.
 * If _array_, each item should be a _string_ containing the name of the author.
* **publisher** (_string_): Publisher entity.
* **date** (_string_): Release date of the current publications. This _should_ be updated when the content of the publication gets updated. The format must be &amp;quot;yyyy-mm-dd&amp;quot; (year, month, day: i.e. &amp;quot;2011-10-03&amp;quot;).
* **orientation** (_string_, default: `&amp;quot;both&amp;quot;`): Since ebooks can be read on devices supporting different orientations, the publication orientation can be defined. Possible options are _&amp;quot;both&amp;quot;_, _&amp;quot;portrait&amp;quot;_, _&amp;quot;landscape&amp;quot;_, all lowercase.
* **zoomable** (_bool_, default: false): Since ebooks can be read on touch devices supporting pinch to zoom, the author might choose to allow zoom of the page, instead of using a specific JavaScript solution.
* **cover** (_string_): relative path to the location of the PNG file.

Extensions:

* Proprietary extensions can be added to the file, prefixed with a &amp;quot;dash&amp;quot; character (`-`), the name of the platform, another &amp;quot;dash&amp;quot; and then the name of the property. For example: `-baker-background`, `-treesaver-loop-articles`, and so on. For more examples, see the [Baker extensions](http://github.com/Simbul/baker/wiki/Book.json-baker-extension-parameters).