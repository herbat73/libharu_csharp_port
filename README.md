<div align="center">

# LibHaru for C#

**A pure managed .NET port of the Haru Free PDF Library.**
Create PDF documents from code — no native DLLs, no P/Invoke, no external dependencies.

[![.NET Build and Test](https://github.com/herbat73/libharu_csharp_port/actions/workflows/dotnet_build_and_test.yml/badge.svg)](https://github.com/herbat73/libharu_csharp_port/actions/workflows/dotnet_build_and_test.yml)
[![NuGet](https://img.shields.io/nuget/v/LibHaruSharp.svg)](https://www.nuget.org/packages/LibHaruSharp)
[![NuGet downloads](https://img.shields.io/nuget/dt/LibHaruSharp.svg)](https://www.nuget.org/packages/LibHaruSharp)
![.NET 10](https://img.shields.io/badge/.NET-10.0-512BD4)
[![License: Zlib/libpng](https://img.shields.io/badge/license-zlib%2Flibpng-blue)](#license)

```powershell
dotnet add package LibHaruSharp
```

</div>

---

## Why this project exists

[Haru (libHaru)](http://libharu.org/) is a well-known C library for generating PDF files. Using it from .NET normally means shipping native binaries for every platform and wrapping them with P/Invoke.

This project removes that burden. The whole library has been **rewritten in C#**, so you add one managed assembly and generate PDFs on any platform that runs .NET. The goal is to stay faithful to the behavior of the original C library while giving .NET developers a native, easy-to-deploy implementation.

> **Note:** This is an experimental, AI-assisted port (see [Acknowledgments](#acknowledgments)). It is verified against the original C output by an extensive automated test suite, but review it against your own requirements before using it in production.

## Features

| Area | What is supported |
| --- | --- |
| **Drawing** | Lines, curves, rectangles, circles, ellipses, arcs, clipping, colors (RGB, CMYK, gray), dash patterns, shadings |
| **Text** | Text positioning, alignment, spacing, rotation, text-width measurement |
| **Fonts** | The 14 standard PDF fonts, Type 1 (AFM/PFB/PFA), TrueType and OpenType/CFF with embedding and subsetting |
| **Encodings** | ISO 8859-1…16, Windows code pages 1250–1258, KOI8-R, UTF-8, CJK (Japanese, Korean, Simplified and Traditional Chinese) |
| **Images** | PNG, JPEG, raw pixel data, CCITT Group 4 black-and-white, image masks and soft masks |
| **Navigation** | Outlines (bookmarks), destinations, page labels, page transitions, viewer preferences |
| **Annotations** | Links, text notes, free text, shapes, markup, stamps, widgets, basic 3D |
| **Security** | Password protection and permission flags (Standard Security handler, RC4) |
| **Archiving** | PDF/A metadata and output intents, embedded file attachments |
| **Output** | Deflate compression for pages, images and metadata; save to file or stream |

The public API is exposed in two ways:

- **`PdfDocument`, `PdfPage`, `PdfFont`, …** — an object-oriented C# API (recommended).
- **`HPdf`** — a facade that mirrors the original `HPDF_*` function names, which makes it easy to port existing C code.

## Getting started

### Requirements

- [.NET 10 SDK](https://dotnet.microsoft.com/download) or later

### Install from NuGet

```powershell
dotnet add package LibHaruSharp
```

### Build from source

```powershell
git clone https://github.com/herbat73/libharu_csharp_port.git
cd libharu_csharp_port
dotnet build LibHaruSharp.sln
```

Then reference the `LibHaru` project from your own solution:

```powershell
dotnet add reference path/to/LibHaru/LibHaru.csproj
```

### Your first PDF

```csharp
using LibHaru;

using var pdf = PdfDocument.New();

var page = pdf.AddPage();
var font = pdf.GetFont("Helvetica");

// Title
page.BeginText();
page.SetFontAndSize(font, 24);
page.TextOut(50, page.Height - 80, "Hello from LibHaru for C#!");
page.EndText();

// A simple box
page.Rectangle(50, page.Height - 140, 200, 40);
page.Stroke();

pdf.SaveToFile("hello.pdf");
```

### Using a TrueType font

```csharp
using LibHaru;

using var pdf = PdfDocument.New();
pdf.SetCompressionMode(CompressionMode.All);

string fontName = pdf.LoadTTFontFromFile("MyFont.ttf", embedding: true);
var font = pdf.GetFont(fontName, "UTF-8");

var page = pdf.AddPage();
page.BeginText();
page.SetFontAndSize(font, 18);
page.TextOut(50, page.Height - 80, "Embedded font, full Unicode text.");
page.EndText();

pdf.SaveToFile("truetype.pdf");
```

### Adding an image

```csharp
var image = pdf.LoadPngImageFromFile("logo.png");
page.DrawImage(image, x: 50, y: 600, width: 120, height: 60);
```

### Protecting a document with a password

```csharp
pdf.SetPassword(ownerPassword: "owner-secret", userPassword: "user-secret");
pdf.SetEncryptionMode(PdfEncryptMode.R3, keyLength: 128);
```

More complete examples are available in the [demos](#demos) below.

## Demos

The repository ports all of the original C demos to C#. Each one produces a PDF so you can see what the library can do:

| Topic | Demos |
| --- | --- |
| Graphics | `line_demo`, `arc_demo`, `ext_gstate_demo`, `grid_sheet` |
| Text and fonts | `text_demo`, `text_demo2`, `font_demo`, `ttfont_demo`, `jpfont_demo`, `encoding_list`, `character_map` |
| Images | `image_demo`, `png_demo`, `jpeg_demo`, `raw_image_demo` |
| Navigation | `outline_demo`, `link_annotation`, `text_annotation`, `slide_show_demo` |
| Security and archiving | `encryption`, `permission`, `pdf_a_conformance`, `attach` |

- Ready-made sample PDFs are in the [`demo`](demo) folder.
- The original C demo sources are kept in `demo/original` for comparison.
- Fresh output is written to the `artifacts` folder whenever the smoke-test project runs.

## Testing and quality

The project is checked on every push and pull request by GitHub Actions. Quality is verified in several layers:

| Layer | Project | Purpose |
| --- | --- | --- |
| Unit tests | `LibHaru.Tests` | xUnit tests for documents, pages, fonts, encoders, resources and error handling, with code-coverage reporting |
| Smoke tests | `LibHaru.SmokeTests` | Generates real PDFs (all compatibility demos, font and image fixtures), then re-reads them to validate structure |
| Reference checks | `fixtures/` | Compares output against hashes of PDFs produced by the original C library |
| Visual checks | optional | Renders first pages with Poppler `pdftoppm` and compares pixel profiles |

Run everything locally:

```powershell
dotnet test LibHaru.Tests/LibHaru.Tests.csproj -c Release
dotnet run --project LibHaru.SmokeTests/LibHaru.SmokeTests.csproj
```

## Differences from the original C library

- **Language and runtime:** the entire code base is C# on .NET 10. There is no native code.
- **Idiomatic API:** memory is managed by the garbage collector, and errors are reported through exceptions (and an optional error handler) rather than status codes only.
- **Same coverage:** all 290 public `HPDF_EXPORT` functions from `hpdf.h` have a managed counterpart in the `HPdf` facade.
- **Output may differ byte-for-byte:** the generated PDFs are structurally equivalent and render the same, but metadata and object serialization can differ from the C output.

For module-by-module migration details and status, see [PORTING.md](PORTING.md).

## Project layout

```text
LibHaru/              The library (public API in Public/, implementation in Internal/)
LibHaru.Tests/        Unit tests
LibHaru.SmokeTests/   End-to-end PDF generation and verification
demo/                 Sample PDFs and original C demo sources
doc/                  Additional documentation
PORTING.md            Migration notes and status
```

## Contributing

Issues and pull requests are welcome. Before submitting a change, please make sure the solution builds and the tests pass:

```powershell
dotnet build LibHaruSharp.sln
dotnet test LibHaru.Tests/LibHaru.Tests.csproj -c Release
```

## License

Haru is distributed under the **zlib/libpng License**, one of the most permissive open-source licenses. You may use it for any purpose, including commercial applications.

```text
Copyright (C) 1999-2006 Takeshi Kanno
Copyright (C) 2007-2009 Antony Dovgal
Copyright (C) 2026 Adam Adamczyk (C# port)

This software is provided 'as-is', without any express or implied warranty.

In no event will the authors be held liable for any damages arising from the
use of this software.

Permission is granted to anyone to use this software for any purpose, including
commercial applications, and to alter it and redistribute it freely, subject
to the following restrictions:

 1. The origin of this software must not be misrepresented; you must not claim
    that you wrote the original software. If you use this software in a
    product, an acknowledgment in the product documentation would be
    appreciated but is not required.
 2. Altered source versions must be plainly marked as such, and must not be
    misrepresented as being the original software.
 3. This notice may not be removed or altered from any source distribution.
```

## Acknowledgments

- **Takeshi Kanno** and **Antony Dovgal**, authors of the original [libHaru](http://libharu.org/) ([source](https://github.com/libharu/libharu)).
- **Information-technology Promotion Agency (IPA), Japan**, whose Exploratory Software Project supported the development of Haru.
- **All users of libHaru**, in particular Thomas Nimstad, LeslieM, Par Hogberg, adenelson, Riccardo Cohen, sea_sbs and Andrew, who gave very useful advice.
- **Adobe Systems Inc.**, for publishing the PDF specification.
- **ChatGPT / Codex (GPT-5.5)**, which assisted with the migration from C to C#.
