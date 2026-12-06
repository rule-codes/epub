# epub

Use this package for the `EPUB` namespace that the EPUB packages share. It declares `EPUB` and nothing else. To render HTML into an EPUB publication, use swift-epub-render (`EPUB.Render`). The format itself is W3C's EPUB 3, in swift-w3c-epub, and its container is ISO/IEC 21320, in swift-iso-21320.

## Laws

- `EPUB` is an uninhabited namespace. A package named `epub-x` declares `EPUB.X` beneath it and depends on this package.
