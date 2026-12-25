# Barcode and QR code generator (WPF)

A small C# WPF desktop demo that shows a product list and draws barcodes and QR codes with [ZXing.Net](https://github.com/micjahn/ZXing.Net).

| Window | What it does |
|---|---|
| `MainWindow` | Product list with name, price and barcode number |
| `BarcodeApp` | Generates a Code 128 barcode image |
| `QRCodeApp` | Generates a QR code image |

The encoded values are sample data in the code.

## Run

Needs Windows, Visual Studio 2022 and .NET Framework 4.8.

1. Open `Barcode_wpf.sln`.
2. Restore NuGet packages (Visual Studio does this on the first build).
3. Press F5.
