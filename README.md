# NEXUS

Lightweight Windows 11 control panel (C# / .NET 10 / WPF / MVVM) with a cyberpunk UI.

## Status
Milestone 1: solution layout, WPF shell, sidebar navigation, theme. All ten modules are listed
but show a "not implemented yet" page. **This code has not been compiled or run yet.**

## Build (Windows, .NET 10 SDK)
```powershell
./scripts/bootstrap.ps1          # creates the solution, restores, builds Release, runs tests
dotnet run --project src/NEXUS.App -c Release
```

## Layout
- `src/NEXUS.Core` - abstractions and models (no UI, no OS dependencies)
- `src/NEXUS.Infrastructure` - storage paths, later SQLite, PDH/Win32 monitoring
- `src/NEXUS.App` - WPF views, view models, theme, DI composition root
- `tests/NEXUS.Tests` - xUnit tests

See ARCHITECTURE.md, SECURITY.md, PERFORMANCE.md.
