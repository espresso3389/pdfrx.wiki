The following fragment enables text selection feature:

PdfViewer.asset(
  'assets/test.pdf',
  enableTextSelection: true,
  ...
),

If you want to handle text selection changes, you can use [PdfViewerParams.onTextSelectionChange](https://pub.dev/documentation/pdfrx/latest/pdfrx/PdfViewerParams/onTextSelectionChange.html) like the following fragment:

```dart
PdfViewer.asset(
  'assets/test.pdf',
  enableTextSelection: true,
  onTextSelectionChange: (selections) {
    ...
  }
),
```

`selections` is a list of [PdfPageText](https://pub.dev/documentation/pdfrx/latest/pdfrx/PdfPageText-class.html) objects.

