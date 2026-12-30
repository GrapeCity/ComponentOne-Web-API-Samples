## Powerful .NET Web API Service Components
![ComponentOne Web API Components](https://raw.githubusercontent.com/GrapeCity/ComponentOne-Web-API-Samples/master/ComponentOne.WebAPI.png)

[**Get Started**](https://developer.mescius.com/componentone/get-started?utm_source=GitHub&utm_medium=C1&utm_campaign=C1-Listing-WebAPI) **|** [**Learn More**](https://developer.mescius.com/componentone/net-server-side-web-api?utm_source=GitHub&utm_medium=C1&utm_campaign=C1-Listing-WebAPI) **|** [**Download Trial**](https://developer.mescius.com/componentone/download?utm_source=GitHub&utm_medium=C1&utm_campaign=C1-Listing-WebAPI) **|** [**Demos**](https://developer.mescius.com/componentone/demos/webapi-explorer/?utm_source=GitHub&utm_medium=C1&utm_campaign=C1-Listing-WebAPI) **|** [**Licensing**](https://developer.mescius.com/licensing/net-licensing?utm_source=GitHub&utm_medium=C1&utm_campaign=C1-Listing-WebAPI) **|** [**Pricing**](https://developer.mescius.com/componentone/pricing?utm_source=GitHub&utm_medium=C1&utm_campaign=C1-Listing-WebAPI)

*Extend web, mobile, and desktop applications with server-side services from ComponentOne Web API.*

This repository contains samples that demonstrate how to build and consume ComponentOne Web API services. Explore examples for working with Excel files, reports, data analysis, and other server-side application scenarios.

[ComponentOne Web API](https://developer.mescius.com/componentone/net-server-side-web-api?utm_source=GitHub&utm_medium=C1&utm_campaign=C1-Listing-WebAPI) provides HTTP services built with ASP.NET Web API and ASP.NET Core. These samples help developers evaluate the services, understand their configuration, and adapt implementations for their own applications.

The samples and services demonstrate:

* Importing, exporting, and generating Excel files
* Loading and exporting reports for client applications
* Processing data for analysis through DataEngine services
* Generating barcodes and exporting images
* Working with PDF documents and cloud storage services
* Hosting services for consumption by web, mobile, or desktop clients

ComponentOne Web API is suited to .NET developers building applications that need server-side document processing, reporting, data analysis, or integration features accessible over HTTP.

### **Repository Organization**

Sample projects are organized into folders by framework or scenario. The `ASPNETCore` folder contains ASP.NET Core examples; other folders include Excel, sales analysis, reporting, and Web API Explorer scenarios. Check each project and any sample-specific instructions for dependencies, configuration, and hosting requirements.

The samples are also included with the full ComponentOne download and installation. They reference ComponentOne packages but do not include the packages themselves. Packages can be obtained from NuGet.org.

> [!NOTE]
> **Package naming**: Packages for ASP.NET Core Web API generally begin with `C1.AspNetCore.Api`, such as `C1.AspNetCore.Api.Excel`. Packages for ASP.NET Framework Web API generally begin with `C1.Web.Api`, such as `C1.Web.Api.Excel`. Select the package and version that match the sample’s framework and service.

### **Supported Technologies**

* ASP.NET Web API and ASP.NET Core
* .NET Framework 4.6.2+
* .NET 6+
* C# and HTTP-based services
* Microsoft Visual Studio 2017+
* .NET SDK and CLI
* NuGet package management
* IIS and self-hosted service applications

Service availability, supported formats, and deployment requirements can differ by framework and ComponentOne version.

### **Build and Run Your First Sample**

1. **Clone the repository**
```
git clone https://github.com/GrapeCity/ComponentOne-Web-API-Samples.git
```
2. **Choose a sample**
Browse the repository and select a service project that matches your framework and scenario. Review its project files and any sample-specific instructions for required data, packages, and configuration.
3. **Restore dependencies and build**
For a compatible ASP.NET Core sample, open a terminal in the directory containing its project file:
```
dotnet build
```
4. **Run the sample or service**
```
dotnet run
```

The build restores required NuGet dependencies as needed. Once the service starts, use the local address shown in the terminal and follow the sample’s instructions to call an endpoint or launch its client application.

You can also open the sample project or solution in a compatible version of Visual Studio, restore its packages, and start the service.

> [!NOTE]
> Some samples require additional configuration, such as report files, data sources, cloud credentials, or a separate client application. Check the sample’s hosting and licensing requirements before running it. Configure appropriate authentication and authorization before exposing a service beyond your development environment.  

### **Start with Popular Web APIs**

* [Excel Web API](https://github.com/GrapeCity/ComponentOne-Web-API-Samples/tree/master/ASPNETCore/WebApiExplorer/src/Views/Excel):  Import, export, generate, and merge Excel files through server-side services.
* [FlexReport Web API](https://github.com/GrapeCity/ComponentOne-Web-API-Samples/tree/master/ASPNETCore/WebApiExplorer/src/Views/Report): Load and export reports for client applications.
* [DataEngine Web API](https://github.com/GrapeCity/ComponentOne-Web-API-Samples/tree/master/ASPNETCore/WebApiExplorer/src/Views/DataEngine): Access data and analysis capabilities through HTTP services.

Additional services cover cloud storage, PDF documents, images, and barcodes. Check the documentation for the framework and version used by your application.

### **Licensing & Support**
ComponentOne Web API is licensed as part of ComponentOne Studio Enterprise, ASP.NET MVC Edition, Data Services Edition or WinForms Data Services Edition.

* Licensing: [https://developer.mescius.com/licensing/net-licensing](https://developer.mescius.com/licensing/net-licensing?utm_source=GitHub&utm_medium=C1&utm_campaign=C1-Listing-WebAPI)
* Pricing: [https://developer.mescius.com/componentone/pricing](https://developer.mescius.com/componentone/pricing?utm_source=GitHub&utm_medium=C1&utm_campaign=C1-Listing-WebAPI)
* Support: [https://developer.mescius.com/support/contact](https://developer.mescius.com/support/contact?utm_source=GitHub&utm_medium=C1&utm_campaign=C1-Listing-WebAPI)
* Sales Contact: us.sales@mescius.com
* Read the EULA: [https://developer.mescius.com/legal/eula](https://developer.mescius.com/legal/eula?utm_source=GitHub&utm_medium=C1&utm_campaign=C1-Listing-WebAPI)
* Download a free 30-day trial: [https://developer.mescius.com/componentone/download](https://developer.mescius.com/componentone/download?utm_source=GitHub&utm_medium=C1&utm_campaign=C1-Listing-WebAPI)

### **Documentation Links**

* Get Started: [https://developer.mescius.com/componentone/get-started](https://developer.mescius.com/componentone/get-started?utm_source=GitHub&utm_medium=C1&utm_campaign=C1-Listing-WebAPI)
* Documentation: [https://developer.mescius.com/componentone/docs/webapi](https://developer.mescius.com/componentone/docs/webapi?utm_source=GitHub&utm_medium=C1&utm_campaign=C1-Listing-WebAPI)
* Demos: [https://developer.mescius.com/componentone/demos/webapi-explorer/](https://developer.mescius.com/componentone/demos/webapi-explorer/?utm_source=GitHub&utm_medium=C1&utm_campaign=C1-Listing-WebAPI)

[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](https://github.com/dotnet/winforms/blob/master/LICENSE.TXT)
