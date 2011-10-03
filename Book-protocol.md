The book:// protocol syntax:

```
book://example.org/whatever/whenever/publication.hpub
```

Two great advantages:

* We are able to **uniquely identify** a book: the path is unique, identifies a uniquely owned domain (i.e. "example.org"), a specific path (i.e. "whatever/whenever") and a specific publication (i.e. "publication") and format (i.e. "hpub").
* We are able to **download** a book: the protocol used is the standard HTTP, so you can easily convert book:// in http:// and download the book from that specific location.

Notes:

0. The specific extension can be omitted: in that scenario, the reading software might try to download the extension that is best suited. Baker will download ".hpub" files by default, but the book:// protocol is agnostic so it could point also to a ".epub" version or ".mobi" version or even a pure textual ".html" version.
