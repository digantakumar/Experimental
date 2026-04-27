# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository nature

This is a collection of **independent, unrelated experiments** by Mark Embling — not a single product. Each top-level directory is its own self-contained project with its own solution/build, its own dependencies (vendored DLLs in a `lib/` folder), and no shared code. Treat changes as scoped to one project; do not refactor across projects.

The code is historical (Visual Studio 2010, ASP.NET MVC 2, .NET 3.5/4.0, jQuery 1.4) and is intentionally not "best practice" — see `readme.md`. Avoid modernising unless asked.

## Top-level projects

- `MongoDbNotes/` — Notes app using the **mongodb-csharp** driver (Sam Corder's). ASP.NET MVC 2, .NET 4.0.
- `MongoDbNotes-NoRM/` — Same app re-implemented against the **NoRM** driver. ASP.NET MVC 2, .NET 3.5. Architecturally richer than the original (see below).
- `GridFS/GridFsMvc/` — File upload/download via MongoDB GridFS using the official **MongoDB.Driver**. ASP.NET MVC, .NET 4.0. Single `HomeController`; the controller opens a new `MongoServer` per action by design (acknowledged in source comments).
- `Html5Canvas/` — Static HTML/CSS/JS experiments (`Circles`, `3dTransforms`, `DialMeters`, `Video`). No build step — open `index.html` directly. Pages reference external assets at `assets.markembling.info` and CDN libraries; expect broken media when working offline.
- `FontSizing/` — Two static HTML pages (`PercentBaseThenEms`, `ResetThenPercentBaseThenEms`) comparing font-sizing strategies. Pure CSS demos, no JS.

## Build / run

The three C# projects use **Phantom** (a Boo-based build runner) with vendored `lib/phantom/phantom.exe`. Each has its own `build.cmd` and `build.boo`:

```
cd MongoDbNotes        # or MongoDbNotes-NoRM
build.cmd              # default target → `compile` → msbuild <Solution>.sln /p:configuration=release
```

`GridFS/` has a `.sln` but no Phantom build script — open `GridFS/GridFsMvc.sln` in Visual Studio (or run `msbuild` directly).

There is **no test suite** anywhere in the repo. Do not invent one or claim tests pass.

Dependencies are committed as DLLs under each project's `lib/` (Autofac, dotless, mongodb-csharp/NoRM/MongoDB.Driver, FluentValidation, Phantom). There is no NuGet/`packages.config`; do not add package restore steps.

To run the MVC apps you need a local MongoDB:
- `MongoDbNotes`: `Web.config` `appSettings` keys `mongo-connection` (default `mongodb://localhost`) and `mongo-database` (default `notes`).
- `MongoDbNotes-NoRM`: `connectionStrings` entry `MongoConnection` (default `mongodb://localhost/notes`).
- `GridFS/GridFsMvc`: connection string and DB name (`gridfstest`) are **hardcoded** in `Controllers/HomeController.cs`.

## Architecture notes worth knowing

**MongoDbNotes (mongodb-csharp version)** is deliberately thin:
- `Global.asax.cs` builds the Autofac container, registers controllers, and exposes `ConnectMongo()` / `GetDatabase()` factories used by `ContainerRegistrations`.
- Controllers depend directly on `NoteRepository`, which wraps an `IMongoCollection` and works in raw `Document` / `Oid` types — no entity classes.

**MongoDbNotes-NoRM** is the more elaborate variant and demonstrates a different pattern; reuse its conventions when extending it:
- `Models/Entities/Note.cs` is a POCO; `Models/Mappings/NoteMap.cs` maps it via `MongoConfigurationMap` (registered once in `MvcApplication.ConnectMongoDb`).
- Reads go through **query objects** in `Models/Queries/` implementing `IMultiQuery<T>` / `ISingleQuery<T>` from `Infrastructure/`. Controllers do `new SomeQuery(...).Execute(_mongo)`. Add new reads as new query classes rather than methods on a repository.
- Validation uses **FluentValidation** wired into MVC via `Infrastructure/AutofacValidatorFactory`; validators (e.g. `NoteValidator`) are auto-registered by `ContainerRegistrations` via `AssemblyScanner`.
- `Models/Binders/NoteBinder.cs` is a custom `DefaultModelBinder` registered in `Global.asax.cs` that splits the posted `Tags` string on spaces into `Note.Tags`. Form fields for tags are a single space-separated string.

Both MongoDbNotes variants:
- Use **Autofac** with `AutofacControllerFactory`; dependencies are `InstancePerHttpRequest` / `HttpRequestScoped`. Register new services in `ContainerRegistrations.cs`.
- Use **dotless** for `.less` files via an `httpHandler` in `Web.config`. Site styles live in `Content/Site.less`.
- Use the default MVC route `{controller}/{action}/{id}` with `Note` / `Index` defaults; views are WebForms `.aspx` under `Views/Note/` and `Views/Shared/`.

## Conventions

- Match the existing C# style: tabs are 4 spaces, opening brace on same line, `_camelCase` private fields, XML doc comments on controller actions.
- When adding a new feature to `MongoDbNotes-NoRM`, prefer a new query class + entity + validator over inlining logic in the controller.
- Do not introduce NuGet, package managers, or modern frameworks; keep new dependencies as committed DLLs under the project's `lib/`.
- The `Html5Canvas` and `FontSizing` projects are static — no transpilation, bundling, or package step. Edit HTML/CSS/JS directly.

## Git workflow for this environment

All development on this branch must go to `claude/add-claude-documentation-lK6sB`. Push with `git push -u origin <branch>`; do not push elsewhere without explicit permission. Do not open a PR unless the user asks.
