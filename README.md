# ContractForge

ContractForge is a .NET tool for generating RPC clients, servers, and OpenAPI
specifications from Thrift IDL files. It supports code generation for C# and
TypeScript, enabling seamless cross-language RPC communication.

## Features

- Parse Thrift IDL files using ANTLR.
- Generate C# server code.
- Generate TypeScript client code.
- Generate OpenAPI JSON specifications.
- Command-line interface for easy integration.

## Installation

1. Clone the repository:
   `git clone https://github.com/AdeAttwood/ContractForge.git`
1. Build the solution: `dotnet build ContractForge.slnx`

## Usage

### Installing the Tool

1. Build and pack the tool:
   `dotnet pack src/ContractForge.Cli/ContractForge.Cli.csproj`
2. Install globally:
   `dotnet tool install -g --add-source ./src/ContractForge.Cli/bin/Release ContractForge.Cli`

### CLI Tool

Run the installed tool to generate code from a Thrift file:

```bash
contractforge --entry path/to/thrift/file.thrift --generator csharp-jsonapi
```

You can also specify multiple entry points for services that share common
includes:

```bash
contractforge --entry service1.thrift --entry service2.thrift --generator csharp-jsonapi
```

Options:

- `--entry` (`-e`): Path to the Thrift IDL file. Can be specified multiple times
  for multiple entry points.
- `--generator` (`-g`): Code generator (`csharp-jsonapi` for C#,
  `typescript-client` for TypeScript, or `openapi` for OpenAPI JSON).
- `--include` (`-i`): Add a directory to the list of directories searched for
  include directives. Can be specified multiple times.
- `--output` (`-o`): The output file to save the generated code to (optional,
  defaults to console).

Generated code is output to the console by default. Redirect to a file if
needed, e.g., `contractforge ... > output.cs`, or use the `--output` option.

## Examples

See the `samples/` directory for working examples:

- `DotnetJsonWebApi`: ASP.NET Core Web API with generated C# service.
- `DenoTypescriptClient`: Deno TypeScript client for RPC calls.

The ASP.NET sample supports .NET 9 and .NET 10. Its generated enums and unions
use `JsonStringEnumMemberNameAttribute`, a `System.Text.Json` API introduced in
.NET 9, so the sample does not compile on .NET 8 as generated today. This is a
generated-source API requirement, independent of the CLI runtime requirement;
supporting a .NET 8 sample would require a code-generation fallback rather than
only changing its target framework or package versions.

## Building from Source

ContractForge uses the stable .NET 10.0.102 SDK pinned in `global.json`. The
installed CLI runs on .NET 9 and later.

1. Restore dependencies: `dotnet restore`
2. Build: `dotnet build`
3. Run tests: `dotnet test`

## Contributing

Contributions are welcome! Please submit issues and pull requests.
