# rix/pdf

A native C++20 library for PDF generation.

[Website](https://rixcpp.org) ·
[Registry](https://registry.vixcpp.com) ·
[GitHub](https://github.com/rixcpp/pdf)

`rix/pdf` provides a lightweight PDF writer with an explicit error model,
a structured document API, and a simple public facade.

It is designed for applications that need to generate PDF documents,
reports, invoices, tables, and other printable content directly from C++.

Developed as part of the Rix ecosystem by [Softadastra](https://softadastra.com)
and distributed through the Vix package registry.

## Quick start

Install the package:

```bash
vix add rixcpp/pdf
```

Generate your first PDF:

```cpp
#include <rix/pdf.hpp>

int main()
{
  auto pdf = rix::pdf::module();
  auto doc = pdf.document();
  auto &page = doc.add_page();

  page.text(page.x_left(), page.y_top(), "Hello from rix/pdf");

  auto saved = pdf.save(doc, "hello.pdf");

  return saved.ok() ? 0 : 1;
}
```

## Design

`rix/pdf` is built around three layers.

```txt
core      -> stable primitive types
document  -> document model and user-facing drawing API
writer    -> internal PDF serialization
```

The public API stays simple.

The PDF writing complexity stays inside the writer layer.

## Features

- PDF 1.4 generation
- Multi-page documents
- A4, A3, Letter, Legal, and custom page sizes
- Margins
- Text drawing
- Paragraph wrapping
- Text alignment
- Headings
- Tables
- Lines
- Rectangles
- Filled rectangles
- Circles
- JPEG image embedding
- Document metadata
- Explicit `PdfResult<T>` and `PdfStatus` error handling

## Install

```bash
vix add rixcpp/pdf
```

## Basic usage

```cpp
#include <rix/pdf.hpp>

int main()
{
  auto pdf = rix::pdf::module();
  auto doc = pdf.document();
  auto &page = doc.add_page();

  page.text(page.x_left(),page.y_top(), "Hello from rix/pdf");
  page.text(page.x_left(),page.y_top() - 30.0F,"This PDF was generated from C++.");

  auto saved = pdf.save(doc, "basic.pdf");

  return saved.ok() ? 0 : 1;
}
```

## Error handling

`rix/pdf` does not require users to catch exceptions for normal PDF failures.

Most operations return either:

```cpp
rix::pdf::PdfResult<T>
```

or:

```cpp
rix::pdf::PdfStatus
```

Example:

```cpp
auto saved = pdf.save(doc, "output.pdf");

if (saved.failed())
{
  const auto &error = saved.error();

  // error.code()
  // error.message()
}
```

The public error helpers are available through:

```cpp
pdf.error.to_string(error)
pdf.error.is(error, rix::pdf::PdfErrorCode::InvalidInput)
```

## Text example

```cpp
#include <rix/pdf.hpp>

int main()
{
  auto pdf = rix::pdf::module();
  auto doc = pdf.document();

  doc.set_title("Rix PDF Text Example");
  doc.set_author("Rix");

  auto &page = doc.add_page();
  auto y = page.y_top();

  y = page.heading(page.x_left(),y,"Rix PDF",1);
  y -= 10.0F;

  page.paragraph(
      page.x_left(),
      y,
      page.content_width(),
      "rix/pdf is a small PDF generation library for Rix and Vix.cpp applications. "
      "It keeps common PDF workflows simple while writer internals stay hidden."
  );

  auto saved = pdf.save(doc, "text.pdf");

  return saved.ok() ? 0 : 1;
}
```

## Table example

```cpp
#include <rix/pdf.hpp>

int main()
{
  auto pdf = rix::pdf::module();
  auto doc = pdf.document();
  auto &page = doc.add_page();
  auto y = page.heading(page.x_left(),page.y_top(),"Project table",1);
  y -= 20.0F;

  rix::pdf::Table table;

  table.set_column_widths({
      160.0F,
      160.0F,
      160.0F
  });

  table.add_header({
      "Name",
      "Language",
      "Project"
  });

  table.add_row({
      "Ada",
      "C++",
      "Rix"
  });

  table.add_row({
      "Gaspard",
      "C++",
      "Vix.cpp"
  });

  page.table(
      page.x_left(),
      y,
      table
  );

  auto saved = pdf.save(doc, "table.pdf");

  return saved.ok() ? 0 : 1;
}
```

## Drawing example

```cpp
#include <rix/pdf.hpp>

int main()
{
  auto pdf = rix::pdf::module();
  auto doc = pdf.document();
  auto &page = doc.add_page();

  auto y = page.heading(
      page.x_left(),
      page.y_top(),
      "Drawing primitives",
      1
  );

  y -= 20.0F;

  page.line(
      page.x_left(),
      y,
      page.x_right(),
      y,
      1.5F,
      rix::pdf::Color::blue_color()
  );

  y -= 70.0F;

  page.rect(
      page.x_left(),
      y,
      140.0F,
      50.0F
  );

  page.fill_rect(
      page.x_left() + 170.0F,
      y,
      140.0F,
      50.0F,
      rix::pdf::Color::light_gray()
  );

  page.circle(
      page.x_left() + 380.0F,
      y + 25.0F,
      25.0F,
      1.0F,
      rix::pdf::Color::red_color()
  );

  auto saved = pdf.save(doc, "drawing.pdf");

  return saved.ok() ? 0 : 1;
}
```

## Metadata

```cpp
auto doc = pdf.document();

doc.set_title("Rix PDF Metadata Example")
    .set_author("Rix")
    .set_subject("PDF metadata")
    .set_keywords("rix,pdf,vix,cpp");
```

The default creator is:

```txt
rix/pdf
```

## Public facade API

```cpp
auto pdf = rix::pdf::module();

pdf.document()
pdf.document(page_size, margins)

pdf.write(document)
pdf.save(document, "output.pdf")
pdf.make_text("output.pdf", "content", "title")

pdf.error.to_string(error)
pdf.error.make(code, message)
pdf.error.none()

pdf.image.load_jpeg("image.jpg")
pdf.image.from_jpeg_bytes(bytes)

pdf.writer.write(document)
pdf.writer.save(document, "output.pdf")
pdf.writer.create()

pdf.version()
```

## Core types

```cpp
rix::pdf::Color
rix::pdf::Font
rix::pdf::FontFamily
rix::pdf::FontStyle
rix::pdf::Align
rix::pdf::LineStyle
rix::pdf::PageSize
rix::pdf::Margins
rix::pdf::PdfError
rix::pdf::PdfResult<T>
rix::pdf::PdfStatus
```

## Document model

```cpp
rix::pdf::Document
rix::pdf::Page
rix::pdf::Metadata
rix::pdf::Image
rix::pdf::Table
rix::pdf::TableRow
rix::pdf::TableCell
rix::pdf::TableStyle
rix::pdf::TextStyle
rix::pdf::BorderStyle
```

## Writer layer

The writer layer is available for advanced users, but most applications should use the facade helpers.

```cpp
rix::pdf::writer::PdfWriter writer;

auto data = writer.write(doc);
auto saved = writer.save(doc, "output.pdf");
```

Lower-level writer internals such as object writing, font registries, image registries, escaping, and xref generation are implementation details.

## Build

```bash
vix build
```

## Run examples

```bash
vix run rix_pdf_01_basic
vix run rix_pdf_02_text
vix run rix_pdf_03_table
vix run rix_pdf_04_drawing
vix run rix_pdf_05_metadata
```

## Tests

```bash
vix test
```

## Repository layout

```txt
pdf/
├── include/
│   └── rix/
│       ├── pdf.hpp
│       └── pdf/
│           ├── PdfModule.hpp
│           ├── Version.hpp
│           ├── core/
│           ├── document/
│           └── writer/
├── src/
│   ├── PdfModule.cpp
│   ├── Version.cpp
│   ├── core/
│   ├── document/
│   └── writer/
├── examples/
├── tests/
├── CMakeLists.txt
├── README.md
├── LICENSE
└── vix.json
```

## Ecosystem

`rix/pdf` is part of the Rix ecosystem, a collection of native C++
libraries developed by Softadastra for building efficient applications.

- [Rix](https://rixcpp.org): Native C++ application framework and libraries.
- [Vix.cpp](https://vixcpp.com): A C++ programming platform for native software development.
- [Vix Registry](https://registry.vixcpp.com): Package discovery and distribution.
- [Softadastra](https://softadastra.com): The company behind Rix and Vix.cpp.

## Documentation

Examples and usage instructions are currently available in this repository.

Dedicated documentation will be available on the
[Rix website](https://rixcpp.org).

## Contributing

Bug reports, feature requests, and contributions are welcome through
the [GitHub repository](https://github.com/rixcpp/pdf).

## License

MIT. See [LICENSE](LICENSE) for details.

Copyright (c) Softadastra.
