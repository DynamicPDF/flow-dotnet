# DynamicPDF Source-Available License 1.0

Copyright © 2026 ceTe, Inc. d/b/a ceTe Software.

## 1. Definitions

- **ceTe Software** means ceTe, Inc., a Maryland corporation doing business as ceTe Software.
- **DynamicPDF Flow for .NET** (“Flow”) means the product code and accompanying materials released under this license, in source or compiled form.
- **DynamicPDF Core Suite for .NET** (“Core Suite”) is the PDF library that Flow uses to create and process PDFs.
- **Bundled Core Suite runtime** means the Core Suite runtime included by ceTe Software in the official DynamicPDF.Flow NuGet package.
- **Direct integration** means using Flow or Core Suite from your own application or library code.
- **Bundled use** means running a finished application that includes Flow for its own operation. Section 4 describes the rights that come with that application.

## 2. Flow licensing

### Community license

ceTe Software grants you a worldwide, nonexclusive, royalty-free Community license to use, copy, build, and modify Flow for any qualifying use below.

- **Businesses, sole proprietorships, and individuals.** You may use Flow, including commercially, if you have **less than US$1,000,000 in annual gross revenue**. If you use Flow on behalf of a business, use that business's revenue to determine eligibility under this category.
- **Education.** Students, educators, and educational institutions may use Flow for teaching, coursework, and noncommercial academic research. Administrative and commercial uses qualify only if another category covers them.
- **Open-source projects.** You may use Flow to develop, test, maintain, and distribute a project whose own source code is publicly available under an [OSI-approved license](https://opensource.org/licenses/). Running the project for internal business operations or to provide a commercial product or service requires separate permission unless another category covers the use or the bundled-use rights in Section 4 apply.

### Selecting a license mode

Select the applicable license mode at application startup, before calling `DocumentBuilder.Create()`.

- **Community.** If you use Flow under the Community license, call `Licensing.Community()`. By doing so, you confirm that your use qualifies. Community use requires no registration, user-supplied Flow key, or online activation. Section 3 explains the separate Core Suite requirements for source builds.
- **Subscription.** If you purchased a Flow subscription, call `Licensing.Subscription()`. Your subscription agreement governs that use.

### Client work and commercial licensing

If you develop a custom application that a client will own or control, use the client's circumstances to determine Community eligibility. Select the license mode that applies to the client. The client's Flow rights cover developers working on that application on the client's behalf.

For uses outside this license, obtain a separate written license from ceTe Software. Contact [sales@dynamicpdf.com](mailto:sales@dynamicpdf.com).

## 3. How Core Suite is licensed

| How you get Flow | What you need for Core Suite |
| --- | --- |
| **Install the official DynamicPDF.Flow NuGet package from ceTe Software** | If your use qualifies under Section 2, ceTe Software also grants you a worldwide, nonexclusive, royalty-free license to use the bundled Core Suite runtime solely to support features that Flow exposes through its public API. You may use those features to develop, test, deploy, and ship applications under Section 4. The package includes the entitlement for that use. |
| **Build from the public GitHub source** | Build against the standard DynamicPDF Core Suite for .NET NuGet package. You need your own applicable Core Suite license for non-evaluation use, even if your use of Flow qualifies for the Community license. The applicable Core Suite terms govern evaluation use. |

Use the bundled runtime and its entitlement only as provided in the official Flow package. You may not access or use any bundled Core Suite feature independently of Flow, including by direct reference, reflection, or any other means.

For GitHub source builds and direct Core Suite use, the license that accompanies your separately obtained Core Suite version applies. See the [Core Suite 12.50.0 License Agreement](https://www.nuget.org/packages/ceTe.DynamicPDF.CoreSuite.NET/12.50.0/License) for that release's terms.

You may distribute the bundled entitlement only as part of the official Flow binaries in a finished application under Section 4.

## 4. Redistribution and bundled use

All permissions granted by this license are subject to the restrictions on developer products and competing REST APIs below.

- **Flow source.** You may share original or modified Flow source for uses covered by Section 2 under this same license. Include this license, retain the copyright and attribution notices, and identify any changes you distribute. This permission covers only Flow source.
- **Finished applications.** You may include compiled Flow in your own finished application and distribute it royalty-free. For the official NuGet build, this includes its bundled runtime and entitlement. For a source build, you must have the necessary Core Suite redistribution rights under your own Core Suite terms. Keep the applicable license and notices with the distributed components.
- **End users.** Anyone can run a lawfully distributed finished application with its embedded Flow components regardless of their revenue, including copies shipped before the vendor lost eligibility. For the official build, that permission also covers the embedded Core Suite runtime when used through the application. A customer who makes a direct integration needs the applicable rights for that integration.
- **Developer products.** Shipping Flow as a reusable SDK, thin wrapper, or general-purpose PDF API for others to build against requires separate written permission from ceTe Software. This applies to source and binary distributions of those developer products.
- **Competing REST APIs.** You must obtain separate written permission from ceTe Software before using Flow, including a modified version, to develop, operate, or offer a REST API that competes with ceTe Software’s [DynamicPDF API](https://dpdf.io/). This includes offering PDF generation or processing to third parties through an API as a substitute for a DynamicPDF API feature. This restriction applies whether you charge for access or provide it for free, including when you host the API without distributing Flow. An otherwise eligible billing application may, for example, use Flow to return a customer’s invoice through its own API.

You may license your independently written application code under terms of your choice, subject to any other licenses that apply. This license places no restrictions on the PDFs your application creates.

## 5. When your eligibility ends

If a use stops qualifying, obtain the appropriate license before continuing that use, including shipping new copies or updates. If you breach these terms, your rights under this license end. End users retain the rights in Section 4 for copies that were lawfully distributed to them.

## 6. Warranty and liability

To the fullest extent permitted by law, Flow and the bundled runtime are provided **as is**, without express or implied warranties, including merchantability, fitness for a particular purpose, and noninfringement. To the fullest extent permitted by law, ceTe Software is not liable for damages arising from this license or from use of Flow or the bundled runtime.

ceTe Software reserves all rights it does not expressly grant. This license leaves intact any rights you have under applicable law. Third-party components remain subject to their own license terms.
