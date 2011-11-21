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

1. An HPub publication is a normal **.zip** file with **&quot;.hpub&quot;** extension. You can have a non-zipped HPub.
2. The content format _must_ be **HTML5**.
3. It _must_ contain a file &quot;book.json&quot;, lowercase, following the HPub specifications below.
4. All the assets (CSS, images, JS, ...) _should_ be included in the package and referenced relatively from the HTML5 files.
5. Optionally it should include index.html that will be used as navigation.

### **4. book.json**

The file book.json _must_ be a properly formatted [JSON](http://www.json.org/) file.

An example of the minimal form:
```
{
  &quot;title&quot;: &quot;The Study in Scarlet&quot;,
  &quot;author&quot;: &quot;Arthur Conan Doyle&quot;,
  &quot;url&quot;: &quot;book://bakerframework.com/books/arthurconandoyle-thestudyinscarlet&quot;,
  
  &quot;contents&quot;: [
    &quot;Article-Lorem.html&quot;,
    &quot;Article-Ipsum.html&quot;,
    &quot;Article-Gaium.html&quot;,
    &quot;Article-Sit.html&quot;,
    &quot;Article-Amet.html&quot;
  ]
}
```

An example of the full form:
```
{
  &quot;hpub&quot;: 1,
  &quot;title&quot;: &quot;The Study in Scarlet&quot;,
  &quot;author&quot;: [&quot;Arthur Conan Doyle&quot;],
  &quot;creator&quot;: [&quot;D. Casali&quot;, &quot;M. Colombo&quot;, &quot;A. Morandi&quot;, &quot;F. Fortes&quot;],
  &quot;publisher&quot;: &quot;Baker Pubs&quot;,
  &quot;date&quot;: &quot;2011-08-23&quot;,
  &quot;url&quot;: &quot;book://bakerframework.com/books/arthurconandoyle-thestudyinscarlet&quot;,
  &quot;cover&quot;: &quot;assets/study-in-scarlet.png&quot;,
  
  &quot;orientation&quot;: &quot;both&quot;,
  &quot;zoomable&quot;: false,
  
  &quot;-baker-background&quot;: &quot;#000000&quot;,
  &quot;-baker-vertical-bounce&quot;: true,
  &quot;-baker-index-bounce&quot;: true,
  &quot;-baker-index-height&quot;: 150,
  &quot;-baker-media-autoplay&quot;: true,

  &quot;-treesaver-loopArticles&quot;: &quot;true&quot;,
  
  &quot;contents&quot;: [
    &quot;Book Cover.html&quot;,
    &quot;Book Index.html&quot;,
    {
        &quot;url&quot;: &quot;Front-Article.html&quot;,
        &quot;title&quot;: &quot;The Wonders of Hpub&quot;,
        &quot;author&quot;: &quot;The community&quot;
    },
    &quot;Part1-01.html&quot;,
    &quot;Part1-02.html&quot;,
    &quot;Part1-03.html&quot;,
    &quot;Part1-04.html&quot;,
    &quot;Part1-05.html&quot;,
    &quot;Part1-06.html&quot;,
    &quot;Part1-07.html&quot;,
    &quot;Part2-01.html&quot;,
    &quot;Part2-02.html&quot;,
    &quot;Part2-03.html&quot;,
    &quot;Part2-04.html&quot;,
    &quot;Part2-05.html&quot;,
    &quot;Part2-06.html&quot;,
    &quot;Part2-07.html&quot;,
    &quot;Colophon.html&quot;
  ]
}
```

Required parameters:


* **title** (_string_): Title of the publication
* **author** (_string|array_): Author of the publication. Use an array when more than one author is required, in the defined order.
 * If _array_, each item should be a _string_ containing the name of the author.
* **url** (_string_): Unique identifier of the publication, using the [book:// protocol](https://github.com/Simbul/baker/wiki/Book-protocol).
* **content** (_array_): List of all the pages contained in the publication, in the correct visualization order. Each item should be either a _string_ containing the filename or a file _hash_.
 * If file _hash_, it _must_ have at least the &quot;url&quot; item, pointing to the file.

Optional parameters:

* **hpub** (_number_, default: 1): Version of the HPub specification.
* **creator** (_string|array_): Creator of the publication. Person that edited and prepared the digital publication itself.
 * If _array_, each item should be a _string_ containing the name of the author.
* **publisher** (_string_): Publisher entity.
* **date** (_string_): Release date of the current publications. This _should_ be updated when the content of the publication gets updated. The format must be &quot;yyyy-mm-dd&quot; (year, month, day: i.e. &quot;2011-10-03&quot;).
* **orientation** (_string_, default: `&quot;both&quot;`): Since ebooks can be read on devices supporting different orientations, the publication orientation can be defined. Possible options are _&quot;both&quot;_, _&quot;portrait&quot;_, _&quot;landscape&quot;_, all lowercase.
* **zoomable** (_bool_, default: false): Since ebooks can be read on touch devices supporting pinch to zoom, the author might choose to allow zoom of the page, instead of using a specific JavaScript solution.
* **cover** (_string_): relative path to the location of the PNG file.

Extensions:

* Proprietary extensions can be added to the file, prefixed with a &quot;dash&quot; character (`-`), the name of the platform, another &quot;dash&quot; and then the name of the property. For example: `-baker-background`, `-treesaver-loop-articles`, and so on. For more examples, see the [Baker extensions](http://github.com/Simbul/baker/wiki/Book.json-baker-extension-parameters).