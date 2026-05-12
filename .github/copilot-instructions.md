# Copilot Workspace Instructions

## Project Overview

**SocOps** is a Social Bingo game built with **Blazor WebAssembly (.NET 10)**. Players find people matching questions to mark squares and achieve 5-in-a-row bingo. Questions are SOC/tech-life themed.

## Build & Run

```bash
dotnet build SocOps/SocOps.csproj   # Build (must pass before committing)
dotnet run --project SocOps         # Dev server → http://localhost:5166
dotnet test                          # Tests (when they exist)
```

Dev server runs on **port 5166** by default.

## Architecture

```
SocOps/
├── Components/     # Reusable Blazor UI components
├── Models/         # BingoSquareData, GameState, BingoLine
├── Services/       # BingoGameService (state + localStorage) · BingoLogicService (win detection, board gen)
├── Data/           # Questions.cs — static question bank (edit here to add/change questions)
├── Pages/          # Home.razor is the single entry page
└── wwwroot/css/    # app.css — custom utility classes (Tailwind-like, no external CSS framework)
```

## Key Conventions

- **State management**: `BingoGameService` owns all mutable state; components subscribe via `OnStateChanged` event. Never mutate state directly in components.
- **localStorage**: Game state is persisted via `IJSRuntime` in `BingoGameService`. Storage key: `"bingo-game-state"` (version-gated via `STORAGE_VERSION`).
- **C# style**: PascalCase public members, `_camelCase` private fields.
- **Blazor components**: CSS isolation files (`*.razor.css`) for component-scoped styles; shared utilities live in `app.css`.

## Styling

Custom utility classes in `wwwroot/css/app.css` — see [css-utilities.instructions.md](.github/instructions/css-utilities.instructions.md) for the full reference. Do **not** add Bootstrap or Tailwind — the project intentionally avoids external CSS dependencies.

## Frontend Design

When building or redesigning UI components, follow [frontend-design.instructions.md](.github/instructions/frontend-design.instructions.md) to avoid generic AI aesthetics.

## Before Committing

- [ ] `dotnet build` passes with no errors or warnings
- [ ] No unused `using` directives
- [ ] New questions added to `SocOps/Data/Questions.cs`
- [ ] New services registered in `Program.cs`
