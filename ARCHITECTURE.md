# Architecture

- MVVM with CommunityToolkit.Mvvm. Dependencies point inward: App -> Infrastructure -> Core.
- Composition root is `App.OnStartup` using a minimal `HostApplicationBuilder` (defaults disabled for faster startup).
- Navigation: `MainViewModel` holds `NavItems` from `ModuleCatalog`; selecting one asks `IPageFactory` for a page
  view model (cached). Views are resolved by implicit `DataTemplate` per view-model type.
- Adding a module: flip `IsImplemented`, add a view model + DataTemplate, map it in `PageFactory`.
- Storage root: `%LOCALAPPDATA%\NEXUS` (`AppPaths`). SQLite arrives with the monitoring milestone.

## Decisions
- Native window chrome for now; custom chrome adds risk before the shell is verified.
- Pages are cached after first visit; monitoring pages must pause work when hidden (added with the monitoring engine).
- Core/Infrastructure target `net10.0` until a Windows-only API is needed, which keeps them testable.
