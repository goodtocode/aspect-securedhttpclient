# Goodtocode.SecuredHttpClient

## .NET support policy

- `.NET 11` is the primary/current development and validation target.
- Libraries publish compatibility assets for the current .NET release plus the two previous LTS releases supported by this policy. Today that is `net11.0`, `net10.0`, and `net8.0`.
- When the current .NET release is LTS, publish only the current LTS and the previous LTS.
- When support rolls forward, retire the oldest TFM in the next major package release after consumer-impact review and CI consumer validation.
- `net8.0` is retained as legacy LTS compatibility; it is no longer Microsoft-serviced, so new applications must not deploy on .NET 8.
- Package dependency groups are aligned to each TFM's Microsoft major version. Net10/Net8 consumers are never required to absorb .NET 11 dependencies merely because the package author develops with the current SDK.

## Framework policy

The package is built with **.NET 11 as the primary/current target**, plus the two previous LTS targets:

| Target | Role |
| --- | --- |
| `net11.0` | Primary/current STS target |
| `net10.0` | Previous LTS compatibility target |
| `net8.0` | Older LTS compatibility target; Microsoft no longer services .NET 8, so new deployments should not use it |

When the current .NET release is LTS, the package will support the current LTS plus the previous LTS. NuGet selects the matching asset, so net8/net10 consumers are not required to move to .NET 11.

[![NuGet CI/CD](https://github.com/goodtocode/aspect-securedhttpclient/actions/workflows/gtc-securedhttpclient-nuget.yml/badge.svg)](https://github.com/goodtocode/aspect-securedhttpclient/actions/workflows/gtc-securedhttpclient-nuget.yml)

A secure, resilient HTTP client registration and access token management library for .NET and Blazor. Easily add OAuth2-protected HttpClients to your application with support for both Client Credentials and Authorization Code PKCE flows.

## Supported Frameworks
- .NET 8
- .NET 10
- .NET 11

## Features
- Register HttpClients that automatically acquire and attach OAuth2 access tokens
- Supports Client Credentials and Authorization Code PKCE flows
- Built-in token caching and refresh
- Pluggable token providers via `IAccessTokenProvider`
- Extension methods for adding bearer tokens to requests
- Simple integration with Blazor, ASP.NET Core, and .NET DI

## Installation
Install via NuGet:

```
dotnet add package Goodtocode.SecuredHttpClient
```

## Quick Start

### 1. Register a Secured HttpClient (Blazor/ASP.NET Core)

#### Client Credentials Flow
```csharp
services.AddClientCredentialHttpClient(
    configuration, // IConfiguration
    clientName: "MyApiClient",
    baseAddress: new Uri("https://api.example.com"),
    maxRetry: 5 // optional
);
```

#### Authorization Code PKCE Flow
```csharp
services.AddAuthCodePkceHttpClient(
    configuration, // IConfiguration
    clientName: "MyApiClient",
    baseAddress: new Uri("https://api.example.com"),
    maxRetry: 5 // optional
);
```

#### Custom Registration for Blazor RCL
```csharp
public static IServiceCollection AddAccessTokenHttpClient(
    this IServiceCollection services,
    Action<ResilientHttpClientOptions> configureOptions)
{
    var options = new ResilientHttpClientOptions();
    configureOptions(options);

    if (options.BaseAddress == null)
        throw new ArgumentNullException(nameof(configureOptions), "BaseAddress must be provided.");
    if (string.IsNullOrWhiteSpace(options.ClientName))
        throw new ArgumentNullException(nameof(configureOptions), "ClientName must be provided.");

    services.AddOptions<AuthCodePkceOptions>()
        .ValidateDataAnnotations()
        .ValidateOnStart();
    services.AddScoped<IAccessTokenProvider, DownstreamApiAccessTokenProvider>();
    services.AddScoped<TokenHandler>();

    services.AddHttpClient(options.ClientName, clientOptions =>
    {
        clientOptions.DefaultRequestHeaders.Clear();
        clientOptions.BaseAddress = options.BaseAddress;
    })
    .AddHttpMessageHandler<TokenHandler>()
    .AddStandardResilienceHandler(resilienceOptions =>
    {
        resilienceOptions.Retry.UseJitter = true;
        resilienceOptions.Retry.MaxRetryAttempts = options.MaxRetry;
    });

    return services;
}
```

### 2. Add Bearer Token to HttpClient (Manual)
```csharp
using Goodtocode.SecuredHttpClient.Extensions;

httpClient.AddBearerToken("your-access-token");
```

## Options
- `ClientCredentialOptions`: For client credentials flow (ClientId, ClientSecret, TokenUrl, Scope)
- `AuthCodePkceOptions`: For PKCE flow (ClientId, CodeVerifier, RedirectUri, TokenUrl, Scope)
- `ResilientHttpClientOptions`: For base address, client name, and retry settings

## How It Works
- Token providers implement `IAccessTokenProvider` and handle token acquisition and caching
- `TokenHandler` automatically attaches the access token to outgoing requests
- Resilience is provided via retry policies with jitter

## License
MIT

## Contact
- [GitHub Repo](https://github.com/goodtocode/aspect-securedhttpclient)
- [@goodtocode](https://twitter.com/goodtocode)

## Version History

| Version | Date       | Changes                       |
|---------|------------|-------------------------------|
| 1.1.0   | 2026-01-22 | Bump from .NET 9 to .NET 10   |
## Compatibility and Support

Published packages target .NET 8, .NET 10, and .NET 11. The repository development SDK is pinned in `global.json`; package consumers do not need the repository SDK version and can use a supported SDK for their selected target framework. New development is validated against all three target frameworks. End-of-life target frameworks will be removed in a future breaking release, as documented in the changelog.

This is an open-source, best-effort support project. Supported versions, security reporting, and support expectations are documented in [SECURITY.md](SECURITY.md) and [SUPPORT.md](SUPPORT.md).

## Release Policy

Releases are maintainer-owned, use Semantic Versioning, preserve public compatibility within major versions, and publish package artifacts only from the protected CI/CD workflow. Package versions are not changed for local baseline work. Deterministic packages include SourceLink metadata, XML API documentation, symbols, and package-validation results. Release notes and support-impacting changes must be recorded in [CHANGELOG.md](CHANGELOG.md).
