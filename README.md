# Breach example mods

Example mods for [Breach](https://github.com/BreachAPI/Breach).

- [MoonGravity](MoonGravity): Lowers the player's gravity with `On.` hooks. Press F3 to toggle.

## Setup

You need:

- Axiom Verge (on the beta branch) with Breach installed
- The [.NET SDK](https://dotnet.microsoft.com/download) for `.slnx` solutions

The mods build against the assemblies in your game folder. If the game isn't in the default Steam location, create `Local.props` with something like

```xml
<Project>
  <PropertyGroup>
    <AxiomVergePath>D:\Games\Steam\steamapps\common\Axiom Verge</AxiomVergePath>
  </PropertyGroup>
</Project>
```

or set the `AxiomVergePath` environment variable.

## Build

```bash
dotnet build
```

Each mod's `bin/Debug/` then holds its DLL and `mod.json`.
To copy the mods into the game's `Mods/` folder, run:

```bash
dotnet build -p:DeployToGame=true
```

## Decompiling the game

It's useful to look at a decompilation of the game to figure out how to mod in the stuff you want.

Open `AxiomVerge.exe` from your game folder in a .NET decompiler such as [ILSpy](https://github.com/icsharpcode/ILSpy), [dnSpyEx](https://github.com/dnSpyEx/dnSpy) or [dotPeek](https://www.jetbrains.com/decompiler/).

The `ilspycmd` CLI tool allows you to dump the whole game decomp as a project you can browse in your editor:

```bash
dotnet tool install -g ilspycmd
ilspycmd -p -o AxiomVergeDecomp "<game folder>/AxiomVerge.exe"
```

This also extracts the embedded resources. Nifty.

Make sure to never publish decompiled code directly.

## Happy Modding!