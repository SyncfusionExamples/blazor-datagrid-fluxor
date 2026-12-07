# Blazor DataGrid with Fluxor

## Overview

This repository demonstrates how to integrate a Syncfusion [Blazor DataGrid](https://www.syncfusion.com/blazor-components/blazor-datagrid) with Fluxor state management in a Blazor Web App (.NET 10, interactive server). The sample is a single project and provides a reference architecture for managing Grid data through a centralized Fluxor store instead of directly binding data within UI components. The sample shows how a Syncfusion DataGrid can participate in a predictable state-management workflow while keeping models in a dedicated `Models` folder.

## Key Features

- Demonstrates integration between Syncfusion Blazor DataGrid and Fluxor state management.
- Uses a Blazor Web App (interactive server render mode) targeting .NET 10 with Syncfusion Blazor 35.2.15.
- Shows how DataGrid-related data can be managed through a centralized application state.
- Demonstrates a separation of concerns between UI rendering and state management.
- Uses Fluxor-based state management patterns within a Syncfusion Blazor application.

## Prerequisites

- Visual Studio 2026 or Visual Studio Code
- .NET SDK 10.0 or later

## How to Run the Project

**Visual Studio**

1. Clone or download this repository.
2. Open `FluxorSyncfusionGrid.csproj`.
3. Restore all NuGet packages.
4. Build the project.
5. Run the application using `Ctrl+F5`.

**Visual Studio Code**

1. Open the repository folder in Visual Studio Code.
2. Open the integrated terminal.
3. Navigate to the repository root.

```bash
dotnet restore
dotnet run
```

4. Open the local application URL displayed after the application starts.

## Project Structure

- `Components/` — `App.razor`, `Routes.razor`, and the `Layout/`, `Pages/` (including the DataGrid page), and `FormFields/` Razor components.
- `OrderStore/` — Fluxor actions, effects, reducers, and states.
- `Services/` — the service that calls the Orders API.
- `Models/` — model types.
- `wwwroot/` — static assets (`app.css`, `lib/`).
- `Program.cs`, `appsettings.json` — application startup and configuration.

## Support and Feedback

- For general product questions, visit the [Syncfusion Community Forum](https://www.syncfusion.com/forums) or [Syncfusion Support](https://www.syncfusion.com/support).
- To report an issue specific to this sample, open a GitHub issue in this repository.
- For official Syncfusion DataGrid documentation, see https://help.syncfusion.com/grid-sdk/blazor/data-grid/getting-started

## License

This is a Syncfusion sample project provided to demonstrate product usage. Review the [Syncfusion license terms](https://www.syncfusion.com/sales/pricing?category=ui-components) before using Syncfusion components in your own applications.
