# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project intent

MiniApps is a collection of small, standalone desktop/console apps, each in its own project folder under `src/` and added to `MiniApps.slnx`. Per the README:

- Each app should stay under ~1000 lines of code.
- This is **not** a sandbox/experimentation repo — don't add code just to try things out. Keep each project lean and small.
- When adding a new app, create a new project folder under `src/` + `.csproj` and add it to `MiniApps.slnx`, following the existing pattern (see `ODataQuerySimulator` for a console app, `Borderless` for a WPF app).

## Build & run

Requires the .NET SDK for the version the projects target, plus Windows for the WPF projects. Each `.csproj`'s `<TargetFramework>` is the source of truth; all projects share one .NET version.

When upgrading .NET, change these together:

- `<TargetFramework>` in every `src/*/*.csproj` (WPF projects keep the `-windows` suffix)
- the `UseDotNet@2` `version` in `azure-pipelines.yml`
- package versions that track the .NET major version (`Microsoft.Extensions.*`)

```
dotnet build                                    # build entire solution
dotnet build MiniApps.slnx -c Release            # matches CI (azure-pipelines.yml)
dotnet run --project src/ODataQuerySimulator     # run the OData console app
dotnet run --project src/CronExpressionSimulator # run the cron expression console app
dotnet run --project src/RegexTester             # run the regex tester console app
dotnet run --project src/Borderless              # run the borderless WPF app
dotnet run --project src/ScreenRuler             # run the screen ruler WPF app
```

There are no test projects in this repo currently.

CI (`azure-pipelines.yml`) runs on push to `master` on an Azure Pipelines self-hosted agent (`default` pool) and builds the solution in `Release` / `Any CPU`. `UseDotNet@2` installs the SDK for the job, but `VSBuild@1` compiles with the agent's Visual Studio MSBuild — that Visual Studio must be new enough for the SDK, or CI fails even when local builds pass.

## Projects

- **Borderless** (`src/Borderless/`) — WPF app, `OutputType=WinExe`. A single borderless, non-resizable window (`WindowStyle="None"`, `ResizeMode="NoResize"`) that displays an image (`Image/dawn.jpg`) and is dragged by left-click-and-drag on the window body (`Window_MouseDown` → `DragMove()`). Minimal single-window/single-code-behind structure (`MainWindow.xaml` + `MainWindow.xaml.cs`), no MVVM/DI.
- **ODataQuerySimulator** (`src/ODataQuerySimulator/`) — Console app built on `Microsoft.OData.Core`/`Microsoft.OData.Edm`. Everything lives in `Program.cs`:
  - `EdmModelBuilder` defines an in-memory EDM model for a `Product` entity (mirrors the `Product` POCO's properties).
  - `FilterEvaluator` walks the OData AST (`ODataQueryOptionParser(...).ParseFilter()`) and evaluates `$filter` expressions in-memory against a hardcoded `List<Product>`, without needing an actual OData service. Supports `and`/`or`/`not`, comparison operators, and the string functions `contains`/`startswith`/`endswith`/`tolower`/`toupper`/`trim`/`length`.
  - The `Program.Main` loop is a REPL: reads a `$filter=` expression from stdin, parses+evaluates it, and prints matches; supports `help`, `data`, `exit`/`quit` commands.
  - When extending supported OData syntax, add cases to `EvalBinary`/`EvalFunction`/`ResolveFunctionValue` in `FilterEvaluator` — unsupported node types/operators/functions throw `NotSupportedException` by design (caught and reported in the REPL loop), so no silent fallback behavior is expected.
- **CronExpressionSimulator** (`src/CronExpressionSimulator/`) — Console app built on the [Cronos](https://github.com/HangfireIO/Cronos) NuGet package for cron parsing/scheduling. Everything lives in `Program.cs`: a REPL (`cron>` prompt) that parses a cron expression via `CronExpression.Parse` and prints the next 10 occurrences. Supports standard 5-field expressions, an optional leading seconds field (auto-detected by field count in `ParseFormat`), and `@` macros (`@daily`, `@hourly`, etc.). `GetNextOccurrence` requires the `from` timestamp to be UTC when a `TimeZoneInfo` is supplied — internal timestamps are kept in UTC and only converted to local time for display. Supports `help`/`exit`/`quit` commands.
- **RegexTester** (`src/RegexTester/`) — Console app, no external packages (uses `System.Text.RegularExpressions` from the BCL). Everything lives in `Program.cs`: a two-mode REPL. `pattern>` prompt compiles a `.NET` regex (a 2s `MatchTimeout` guards against catastrophic backtracking); on success it switches to `test [pattern]>` prompt, where each line is matched against the compiled pattern and printed with match/group indices. Inline options (`(?i)`, `(?m)`, etc.) are the supported way to set flags rather than a custom flags syntax. Supports `help`, `pattern` (return to pattern mode), `exit`/`quit` commands.
- **ScreenRuler** (`src/ScreenRuler/`) — WPF app, `OutputType=WinExe`. `MainWindow` is a small control panel (radio buttons + Start button) that launches one of two on-screen measuring tools, both always-on-top and closable via Esc: `MeasureOverlayWindow` is a fullscreen transparent overlay (same pattern as ColorPicker's `PickerOverlayWindow`) where click-dragging draws a line and shows live distance (px) and angle (°) between the two points; `RulerBarWindow` is a semi-transparent, resizable bar with procedurally-drawn tick marks (redrawn on `SizeChanged`) that you resize via `WindowChrome`-provided edge hit-testing and move by dragging its body (`DragMove()`, as in `Borderless`), with a button to toggle horizontal/vertical orientation. All measurements are in WPF logical pixels (DIPs), not device pixels — no DPI-awareness handling, consistent with `ColorPicker`'s existing scope.
