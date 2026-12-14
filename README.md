# Backupator2022

Backupator2022 is a Windows desktop application written in C# with Windows Forms.

The project is in an early stage. It currently contains the basic structure of a .NET Framework 4.7.2 solution, but backup functionality has not yet been implemented.

## Project status

- Platform: Windows
- User interface: Windows Forms
- Language: C#
- Framework: .NET Framework 4.7.2
- Recommended IDE: Visual Studio 2022

## Requirements

- Windows
- Visual Studio 2022
- The **.NET desktop development** workload with the .NET Framework 4.7.2 targeting pack

## Open and run

1. Open `Backupator2022.sln` in Visual Studio.
2. Select the `Debug` configuration.
3. Run the `Backupator2022` project.

You can also build it from a Developer Command Prompt:

```powershell
msbuild Backupator2022.sln /p:Configuration=Debug
```

## Build a release

```powershell
msbuild Backupator2022.sln /p:Configuration=Release
```

The generated executable will be located at:

```text
Backupator2022\bin\Release\Backupator2022.exe
```

## License

This project is distributed under the MIT License. See [LICENSE](LICENSE) for the full terms.

