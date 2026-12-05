# DynamicPDF Flow for .NET

DynamicPDF Flow for .NET (“Flow”) is a PDF generation library built on DynamicPDF Core Suite for .NET (“Core Suite”). Use Flow’s fluent C# API to lay out text, tables, and images. Define CSS styles once and reuse them across the document.

## Create your first PDF

This example writes an A4 page with a header, a numbered footer, and a line of text to `output.pdf` in the working directory.

The example uses `Licensing.Community()` and assumes your use qualifies for the [Community license](License.md). If you purchased a subscription, replace that call with `Licensing.Subscription()`. Select your license mode at application startup, before calling `DocumentBuilder.Create()`.

```csharp
using DynamicPDF.Flow;

Licensing.Community();

DocumentBuilder.Create()
    .DefaultUnit(LengthUnit.Point)
    .Title("DynamicPDF Flow Sample")
    .Author("Example Application")
    .Pages(page => page
        .Size(PageSize.A4)
        .Margins(48)
        .Header(header => header.Center("DynamicPDF Flow Sample"))
        .Footer(footer => footer.Center("Page @{page} of @{total}"))
        .Text("Hello from DynamicPDF Flow!"))
    .Save("output.pdf");
```

## Documentation

- [C# examples for tables, images, barcodes, and CSS](tests/DynamicPDF.Flow.Test)
- [DynamicPDF Flow for .NET documentation](https://www.dynamicpdf.com/flow-dotnet/docs/) (planned for launch)

## License

Flow is source-available under the [DynamicPDF Source-Available License 1.0](License.md). Community use is free for businesses, sole proprietorships, and individuals with less than US$1,000,000 in annual gross revenue. It is also free for qualifying educational uses and qualifying open-source projects. For custom applications a client will own or control, eligibility depends on the client.

For qualifying Community use, the official Flow NuGet package includes rights to use its bundled Core Suite runtime through the Flow API. Building Flow from source requires your own applicable Core Suite license for non-evaluation use.
