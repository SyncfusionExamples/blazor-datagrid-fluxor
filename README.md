# Blazor DataGrid with Fluxor

## Overview

This repository demonstrates how to integrate a Syncfusion [Blazor DataGrid](https://www.syncfusion.com/blazor-components/blazor-datagrid) with Fluxor state management in a hosted Blazor application. The solution is organized into separate Client, Server, and Shared projects and provides a reference architecture for managing Grid data through a centralized Fluxor store instead of directly binding data within UI components. The sample shows how a Syncfusion DataGrid can participate in a predictable state-management workflow while sharing models between application layers.

## Key Features

- Demonstrates integration between Syncfusion Blazor DataGrid and Fluxor state management.
- Targets .NET 10 as a standalone Blazor WebAssembly app, using the current project structure.
- Manages DataGrid data through a centralized Fluxor store (actions, reducers, effects, state).
- Includes the solution file `FluxorSyncfusionGrid.slnx`.

## Prerequisites

- Visual Studio 2026 or Visual Studio Code
- .NET 10 SDK

## How to Run the Project

**Visual Studio**

1. Clone or download this repository.
2. Open `FluxorSyncfusionGrid.slnx`.
3. Restore all NuGet packages and build the solution.
4. Run the application using `Ctrl+F5`.

**Visual Studio Code**

```bash
dotnet restore
dotnet run
```

## Project Structure

- `Layout/` — main layout and navigation menu.
- `Pages/` — the DataGrid page (`Home.razor`), the edit forms and sample pages.
- `OrderStore/` — Fluxor actions, reducers, effects and state.
- `Services/` — `OrderService`, which calls the Orders web service configured in `wwwroot/appsettings.json`.
- `Models/` — models shared by the store and the pages.

## Support and Feedback

- For general product questions, visit the [Syncfusion Community Forum](https://www.syncfusion.com/forums) or [Syncfusion Support](https://www.syncfusion.com/support).
- To report an issue specific to this sample, open a GitHub issue in this repository.
- For official Syncfusion DataGrid documentation, see https://help.syncfusion.com/grid-sdk/blazor/data-grid/getting-started

## License

This is a Syncfusion sample project provided to demonstrate product usage. Review the [Syncfusion license terms](https://www.syncfusion.com/sales/pricing?category=ui-components) before using Syncfusion components in your own applications.
