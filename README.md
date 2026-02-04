# dotnet-skills

Agent Skills for .NET development, following the [Agent Skills](https://agentskills.io/home) open standard.

## Installation

```bash
npx skills add im5tu/dotnet-skills
```

## Available Skills

| Skill | Description |
|-------|-------------|
| dotnet-aot-analysis | Analyzes and configures a .NET project or solution for Native AOT compatibility |
| dotnet-centralise-packages | Converts a .NET solution to use Central Package Management (CPM) |
| dotnet-enable-autocomplete | Enables tab autocomplete for the dotnet CLI |
| dotnet-enable-testing-platform | Enables the Microsoft Testing Platform runner in global.json |
| dotnet-json-polymorphic | Configures polymorphic JSON serialization with [JsonPolymorphic] and [JsonDerivedType] attributes |
| dotnet-source-gen-json | Configures System.Text.Json source generation for AOT-compatible JSON serialization |
| dotnet-source-gen-logging | Converts logging to use the LoggerMessage source generator for high-performance, AOT-compatible logging |
| dotnet-source-gen-options-validation | Converts options validation to use the compile-time source generator for AOT-compatible validation |
| dotnet-source-gen-regex | Converts Regex instances to use the compile-time source generator |
| dotnet-update-packages | Lists and updates outdated NuGet packages in .NET projects |

## Compatibility

Works with any Agent Skills compatible tool:

- Claude Code
- Cursor
- GitHub Copilot
- Other compatible agents
