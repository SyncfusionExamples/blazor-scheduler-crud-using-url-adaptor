# How to perform CRUD operations in Blazor Scheduler using URL Adaptor

A quick start project demonstrating CRUD operations on a [Blazor Scheduler](https://www.syncfusion.com/scheduler-sdk/blazor-scheduler) component using the URL Adaptor of Blazor DataManager. Provides practical implementation for managing scheduler events through HTTP-based data operations.

## Features

- **CRUD operations with URL adaptor** - Demonstrates how to perform Create, Read, Update, and Delete operations in the Scheduler using the Syncfusion DataManager URL Adaptor.
- **Remote data binding** - Connects the Scheduler to server-side APIs for loading and managing appointment data dynamically.
- **RESTful API integration** - Shows how Scheduler requests are processed through HTTP endpoints for seamless data communication.
- **Automatic data synchronization** - Updates Scheduler appointments in real time by synchronizing changes with the backend service.
- **Event creation and editing** - Supports adding, modifying, and removing appointments through the Scheduler's built-in editor.
- **Server-side data processing** - Demonstrates handling scheduling operations on the server for improved scalability and maintainability.
- **DataManager support** - Utilizes Syncfusion DataManager and URL Adaptor to simplify communication between the Scheduler and web services.
- **Scalable data management** - Provides an efficient approach for working with large scheduling datasets stored in remote databases.
- **Syncfusion Scheduler integration** - Showcases remote CRUD capabilities available in the Syncfusion Blazor Scheduler component.

## Prerequisites

* [.NET SDK 10.0](https://dotnet.microsoft.com/en-us/download/dotnet/10.0) or later
* [Visual Studio 2026](https://visualstudio.microsoft.com/downloads/) or [Visual Studio Code](https://code.visualstudio.com/)

## How to run the project

**Visual Studio 2026**:

* Checkout this project to a location in your disk.
* Open the project (`Url Adaptor.csproj`) file.
* Restore the NuGet packages.
* Run the project.

**Visual Studio Code**:

* Clone or download this repository.
* Open the repository folder in Visual Studio Code.
* Open the integrated terminal.
* Ensure that you are in the repository root directory where the (`Url Adaptor.csproj`) file is located.
* Restore the project dependencies:

```bash
dotnet restore
```

* Run the application:

```bash
dotnet run
```

Open the URL displayed in the terminal after the application starts.

## Documentation

**Blazor framework documentation:**
- Introduction: https://blazor.syncfusion.com/documentation/introduction
- Scheduler Component: https://help.syncfusion.com/scheduler-sdk/blazor/schedule/getting-started-with-server-app
- URL Adaptor & Data Binding: https://help.syncfusion.com/scheduler-sdk/blazor/schedule/data-binding#url-adaptor

**Additional resources:**
- [Syncfusion Blazor Documentation](https://help.syncfusion.com)
- [Syncfusion Components](https://blazor.syncfusion.com/demos/)

## Support

For issues or questions, refer to the Syncfusion documentation or contact support.
