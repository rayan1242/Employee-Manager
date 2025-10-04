# Employee Management System (DesktopProject)

A simple Windows Forms desktop application for managing employee records. This project is built with .NET Framework 4.7.2 and provides basic CRUD operations (Create, Read/Search, Update, Delete) along with account creation and login forms.

## Table of contents
- About
- Features
- Screenshots
- Prerequisites
- Build & Run (Visual Studio)
- Project structure
- Contributing
- License

## About

This project implements an Employee Management System as a Windows desktop application. It uses .NET Framework 4.7.2 and traditional Windows Forms for UI. The app's entry point is `Program.cs` which launches `Form1` (the main menu). From the main form you can navigate to:

- Add Employee
- Search Employee
- Update Employee
- Delete Employee
- Create Account
- Login

## Features

- Add new employee records
- Search and view employee details
- Update existing employee records
- Delete employee records
- Simple account creation and login UI

## Screenshots

The repository includes an `image/` folder with sample screenshots and images used in the app. Example images:

- `image/Employee.jpg`
- `image/Employees.jpg`
- `image/FrontPage.jpg`

You can preview these on GitHub by navigating to the `image/` folder or embedding images in this README. Example:

![FrontPage](image/FrontPage.jpg)

## Prerequisites

- Windows (development/tested on Windows 10/11)
- Visual Studio 2017/2019/2022 (or newer) with .NET desktop development workload
- .NET Framework 4.7.2 (installed — Visual Studio typically provides this)

Note: Project references are included via the `packages/` folder and `packages.config`. If using NuGet restore inside Visual Studio, ensure package restore is enabled.

## Build & Run (Visual Studio)

1. Open `DesktopProject.sln` in Visual Studio.
2. If prompted, restore NuGet packages (Tools → NuGet Package Manager → Restore Packages or right-click solution → Restore NuGet Packages).
3. Set `DesktopProject` as the startup project.
4. Build the solution (`Build` → `Build Solution` or Ctrl+Shift+B).
5. Run the app (`Debug` → `Start Debugging` or F5) or run without debugging (`Debug` → `Start Without Debugging` or Ctrl+F5).

## Build & Run (command line - MSBuild)

You can build the project using MSBuild (installed with Visual Studio Developer Tools):

```powershell
msbuild DesktopProject.sln /p:Configuration=Debug
```

This will produce the executable in `DesktopProject\bin\Debug\`.

## Project structure

- `DesktopProject/` - main project folder with source code and forms
  - `Form1.cs` - main menu form
  - `AddEmployee.cs` - form to add a new employee
  - `SearchEmployee.cs` - form to search employee records
  - `UpdateEmployee.cs` - form to update employee details
  - `DeleteEmployee.cs` - form to remove employees
  - `CreateAccount.cs`, `Login.cs` - account management forms
  - `Program.cs` - application entry point
- `image/` - UI images and screenshots
- `packages/` - NuGet packages referenced by the project (checked into repo)

## Contributing

If you'd like to contribute:

1. Fork the repository.
2. Create a new branch for your feature or fix.
3. Commit changes and open a pull request with a clear description of your changes.

Small suggestions:
- Add XML documentation to public methods where needed.
- Add unit tests or integration tests if you extract business logic into testable classes (Windows Forms UI code is harder to unit test directly).

## Notes & Recommendations

- Consider moving package references to NuGet package references (PackageReference) and removing checked-in `packages/` content to reduce repo size.
- Consider extracting data access to a separate class/library so it can be tested independently.
- If you plan to publish releases, add a signed release build and include an installer (e.g., MSIX or WiX).


---

