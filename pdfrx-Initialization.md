For pdfrx, if you use Flutter widgets like [PdfViewer](https://pub.dev/documentation/pdfrx/latest/pdfrx/PdfViewer-class.html) or [PdfDocumentViewBuilder](https://pub.dev/documentation/pdfrx/latest/pdfrx/PdfDocumentViewBuilder-class.html), they implicitly initialize the library by calling [pdfrxFlutterInitialize](https://pub.dev/documentation/pdfrx/latest/pdfrx/pdfrxFlutterInitialize.html).

But if you use [PdfDocument](https://pub.dev/documentation/pdfrx/latest/pdfrx/PdfDocument-class.html) directly, you should explicitly do one of the following things:

- Call [pdfrxFlutterInitialize](https://pub.dev/documentation/pdfrx/latest/pdfrx/pdfrxFlutterInitialize.html)
- Call [pdfrxInitialize](https://pub.dev/documentation/pdfrx/latest/pdfrx/pdfrxInitialize.html)
- Initialize things by yourself

The first one is the recommended and the easiest way to initialize Flutter app.

For pure Dart apps (or even some of Flutter apps), you can use [pdfrxInitialize](https://pub.dev/documentation/pdfrx/latest/pdfrx/pdfrxInitialize.html).

## Initialize things by yourself

Basically, these initialization functions do the following things:

- Set [Pdfrx.loadAsset](https://pub.dev/documentation/pdfrx/latest/pdfrx/Pdfrx/loadAsset.html)
- Set [Pdfrx.getCacheDirectory](https://pub.dev/documentation/pdfrx/latest/pdfrx/Pdfrx/getCacheDirectory.html)
- Map PdfDocument [factory/interop functions](https://pub.dev/documentation/pdfrx/latest/pdfrx/PdfrxEntryFunctions-class.html) to actual platform ones
- Download PDFium binary on-demand ([pdfrxInitialize](https://pub.dev/documentation/pdfrx/latest/pdfrx/pdfrxInitialize.html) only)

## Cache directory

The mechanism to locate cache directory is different between pure Dart apps and Flutter apps:

Type      | Cache 
----------|--------------------------------
Pure Dart | the cache directory is obtained using [Directory.systemTemp](https://api.flutter.dev/flutter/dart-io/Directory/systemTemp.html).
- For Flutter apps, the cache directory is obtained using [path_provider.getTemporaryDirectory](https://pub.dev/documentation/path_provider/latest/path_provider/getTemporaryDirectory.html)

So, it's basically safe to call [pdfrxInitialize](https://github.com/espresso3389/pdfrx/blob/master/packages/pdfrx_engine/lib/src/pdfrx_initialize_dart.dart#L21) on mobile platforms. But please note that the cache directory obtained may be different; [Directory.systemTemp](https://api.flutter.dev/flutter/dart-io/Directory/systemTemp.html) vs. [path_provider.getTemporaryDirectory]

