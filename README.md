# learningapp

[![.NET](https://github.com/kumar241982/learningapp/actions/workflows/dotnet.yml/badge.svg)](https://github.com/kumar241982/learningapp/actions)

A simple ASP.NET Core Razor Pages learning application created with .NET 8.

## Prerequisites

- .NET SDK 8.x: https://dotnet.microsoft.com/download

## Build & run locally

From the repository root:

```bash
# restore
dotnet restore

# build
dotnet build

# run the web app
dotnet run --project learningapp
```

Or change directory into `learningapp/` and run `dotnet run`.

## Tests

If the repository contains test projects, run:

```bash
dotnet test
```

## CI

A GitHub Actions workflow is configured to build (and run tests if present) on push and pull requests to `main`.

---

## Contributing

Feel free to open issues or pull requests.

## License

MIT - add a `LICENSE` file to set a license.
