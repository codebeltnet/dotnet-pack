# .NET Pack from Codebelt

Uses the .NET CLI `dotnet pack` [command](https://learn.microsoft.com/en-us/dotnet/core/tools/dotnet-pack) to retrieve previously [build](https://github.com/codebeltnet/jobs-dotnet-build) projects and packs them into a NuGet package.

> This action is part of the Codebelt umbrella and ensures a consistent way of: 
> 
> - Defining your CI/CD pipeline 
> - Structuring your repository
> - Keeping your codebase small and feasible
> - Writing clean and maintainable code
> - Deploying your code to different environments
> - Automating as much as possible
>
> A paved path to excel as a DevSecOps Engineer.

## Usage

To use this action in your GitHub repository, you can follow these steps:

```yaml
uses: codebeltnet/dotnet-pack@v3
```

### Inputs

```yaml
with:
  # Optional path to the project(s) file to build. Supports globbing.
  projects: ''
  # Sets the verbosity level of the command.
  # Allowed values are q[uiet], m[inimal], n[ormal], d[etailed], and diag[nostic].
  verbosity-level: 'quiet'
```

### Outputs

```yaml
outputs:
  # Comma-separated NuGet package IDs of the projects that are packable in the pack scope.
  package-ids:
```

`package-ids` is resolved by MSBuild for the same projects and configuration that are packed, including `Directory.Build.props`, `Directory.Build.targets`, conditional properties and the solution configuration, so it lists every package the pack is expected to produce without reading the produced packages. Adding, removing or renaming a packable project changes it without any separate package list.

### Reusable Workflow

A complementary [jobs-dotnet-pack](https://github.com/codebeltnet/jobs-dotnet-pack) reusable workflow is available, allowing you to fully leverage the Codebelt experience in your GitHub Actions pipeline.

## Examples

### Pack

```yaml
- name: Pack for Release
  uses: codebeltnet/dotnet-pack@v3
```

### Pack and resolve the expected package IDs

```yaml
- id: pack
  name: Pack for Release
  uses: codebeltnet/dotnet-pack@v3
- name: Show the expected package IDs
  run: echo "${{ steps.pack.outputs.package-ids }}"
```

## Caller workflows to showcase the Codebelt experience

### Basic CI/CD Pipeline

- Bootstrapper API - https://github.com/codebeltnet/bootstrapper/blob/main/.github/workflows/pipelines.yml
- Extensions for Asp.Versioning API - https://github.com/codebeltnet/asp-versioning/blob/main/.github/workflows/pipelines.yml
- Extensions for AWS Signature Version 4 API - https://github.com/codebeltnet/aws-signature-v4/blob/main/.github/workflows/pipelines.yml
- Extensions for Globalization API - https://github.com/codebeltnet/globalization/blob/main/.github/workflows/pipelines.yml
- Extensions for Newtonsoft.Json API - https://github.com/codebeltnet/newtonsoft-json/blob/main/.github/workflows/pipelines.yml
- Extensions for Swashbuckle.AspNetCore API - https://github.com/codebeltnet/swashbuckle-aspnetcore/blob/main/.github/workflows/pipelines.yml
- Extensions for xUnit API - https://github.com/codebeltnet/xunit/blob/main/.github/workflows/pipelines.yml
- Extensions for YamlDotNet API - https://github.com/codebeltnet/yamldotnet/blob/main/.github/workflows/pipelines.yml
- Shared Kernel API - https://github.com/codebeltnet/shared-kernel/blob/main/.github/workflows/pipelines.yml
- Unitify API - https://github.com/codebeltnet/unitify/blob/main/.github/workflows/pipelines.yml

### Intermediate CI/CD Pipeline

- Savvy I/O - https://github.com/codebeltnet/savvyio/blob/main/.github/workflows/pipelines.yml

### Advanced CI/CD Pipeline

- Cuemon for .NET - https://github.com/gimlichael/Cuemon/blob/main/.github/workflows/pipelines.yml

## Contributing to .NET Pack from Codebelt

Contributions are welcome! 
Feel free to submit issues, feature requests, or pull requests to help improve this action.

### License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

> [!TIP]
> To learn more about the Codebelt experience and offerings, visit our [organization page](https://github.com/codebeltnet) on GitHub.
