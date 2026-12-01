# Repository guide

## Repository overview

Thrive Launcher is a cross-platform desktop application (Avalonia UI, .NET)
that downloads, installs, and runs Thrive releases and DevBuilds. Clone with
Git LFS installed and with submodules initialized:

```sh
git submodule update --init --recursive
```

The main projects are:

- `ThriveLauncher/` is the Avalonia application. It contains the views
  (`Views/*.axaml`), ReactiveUI view models (`ViewModels/`, with
  `MainWindowViewModel` split into partial files by feature), app-side services
  (logging, localization, network access), command-line options
  (`Models/Options.cs`), and the dependency injection setup in `Program.cs`.
- `LauncherBackend/` contains the UI-independent logic: feeds, settings,
  installing and running Thrive, DevCenter access, auto-updating, crash
  reporting, and their models. Services are registered in
  `Utilities/ServiceCollectionExtensions.cs` and are used through their
  interfaces (`I*.cs`).
- `Tests/` contains the xUnit tests (using NSubstitute for mocks).
- `Scripts/` contains the repository helper commands (code checks, tests,
  icons, packaging, containers, and source archives).
- `RevolutionaryGamesCommon/` is a submodule with libraries shared with other
  Revolutionary Games projects, including the code check tooling used by
  `Scripts`.
- `GodotPckTool/` and `create-dmg/` are submodules used by the backend and Mac
  packaging respectively. `tools/` contains bundled third-party binaries (7-zip)
  and `DependencyInstallers/` the bundled .NET installers.

## Building and running

```sh
dotnet restore
dotnet build ThriveLauncher.sln
dotnet run --project ThriveLauncher
```

Icons need to be generated once (requires ImageMagick) with
`dotnet run --project Scripts -- icons`. See `README.md` for packaging and
release instructions; packaging needs to be done on each target platform.

Some features are enabled by build-mode constants passed through the
`MyConstants` MSBuild property (for example `LAUNCHER_STEAM`,
`LAUNCHER_UPDATER_WINDOWS`, `LAUNCHER_UPDATER_MAC`, and
`LAUNCHER_DELAYED_UPDATE_NOTICE`), which are set by `Scripts/PackageTool.cs`.
Keep code guarded by these constants compiling in every mode.

## Testing and verification

Run the checks relevant to the change. The recommended commands are:

```sh
dotnet build ThriveLauncher.sln
dotnet test
dotnet run --project Scripts -- check --diff-only
```

`Scripts check` runs the file checks, a warnings-as-errors compile, JetBrains
inspectcode and cleanupcode, and the rewrite check. Use `--diff-only` to check
only the files with pending changes (staged, unstaged, and untracked files).
It is several minutes faster than a full check, so prefer it when verifying
your changes. Run `check` without it only when every file needs to be checked.
Specific checks can still be selected, for example
`dotnet run --project Scripts -- check files compile --diff-only`.

The cleanupcode and rewrite checks may modify files to fix formatting; review
those changes before committing. The repository's pre-commit hook
(`.pre-commit-config.yaml`) runs a subset of the checks on staged files.

## Localization

All user-visible text must be localized. The English source strings are in
`ThriveLauncher/Properties/Resources.resx`, and `Resources.Designer.cs` is
generated from it, so update both when adding or renaming keys. In views use
`{i18n:Localize KeyName}`; in code use the generated `Resources` properties.
Other languages (`Resources.<language>.resx`) are updated through the
translation platform, so normally only edit the English file. Adding a new
language also requires a manual edit to `ThriveLauncher/Properties/Languages.cs`.

## Change guidelines

- Keep launcher logic in `LauncherBackend` behind service interfaces, and keep
  `ThriveLauncher` focused on UI and view models. Register new services in
  `ServiceCollectionExtensions` (backend) or `ThriveLauncher/Program.cs` (app).
- Code style is enforced by StyleCop, the .NET analyzers, and JetBrains
  inspections configured via `Directory.Build.props` and the shared
  `RevolutionaryGamesCommon` rule sets. Build warnings fail the checks.
- Order class members as: fields first (readonly before non-readonly within the
  same visibility), then constructors, then properties, then methods. Group
  methods and properties by visibility: public, internal, protected, then
  private. Add new members to the right section instead of next to the code you
  are changing.
- Any `if` statement that has an else clause, or a condition spanning multiple
  lines, must use braces.
- Add or update tests in `Tests/` for backend behavior changes.
- Do not commit generated or local files such as build output, `builds/`,
  `Temp/`, inspection results, or IDE user settings.
