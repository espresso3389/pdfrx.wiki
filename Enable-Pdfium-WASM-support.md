
pdfrx now supports Pdfium WASM support on Web. To enable it, you should follow the following steps:

## Adding dependency

Add additional [pdfrx_wasm](https://pub.dartlang.org/packages/pdfrx_wasm) to your dependencies:

```yaml
dependencies:
  pdfrx: ^1.1.20
  pdfrx_wasm: ^1.1.8
```

## Enable Pdfium WASM

You can do it by either index.html's meta tags or sevaral configurations on your Dart code.

### Enable Pdfium WASM on index.html

Set `pdfrx-pdfium-wasm` to `enabled` and optionally set `pdfium-wasm-module-url` to specify Pdfium WASM module path.

```html
<head>
  ...
  <!-- Enable Pdfium WASM support -->
  <meta name="pdfrx-pdfium-wasm" content="enabled">
  <!--
    Optionally, set the URL to the PDFium WASM module using pdfium-wasm-module-url.
  -->
  <meta name="pdfium-wasm-module-url" content="assets/packages/pdfrx_wasm/assets/">
</head>
```

### Enable Pdfium WASM on Dart code

Add codes to set [Pdfrx.webRuntimeType](https://pub.dev/documentation/pdfrx/latest/pdfrx/Pdfrx/webRuntimeType.html) and, optionally [Pdfrx.pdfiumWasmModuleUrl](https://pub.dev/documentation/pdfrx/latest/pdfrx/Pdfrx/pdfiumWasmModulesUrl.html). They should be placed before the actual pdfrx use (typically on `main` function).

```dart
// Enable Pdfium WASM support
Pdfrx.webRuntimeType = PdfrxWebRuntimeType.pdfiumWasm;

// Optionally, set the URL to the PDFium WASM module using Pdfrx.pdfiumWasmModuleUrl.
Pdfrx.pdfiumWasmModuleUrl = 'assets/packages/pdfrx_wasm/assets/';
```

The HTML meta tags are equivalent to the Dart variables and you can even mix them eath other.

