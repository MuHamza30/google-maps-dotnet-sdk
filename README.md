
# Getting Started with Google Maps Platform – Core APIs

## Introduction

This is an API collection of all of the current Google Maps Platform Core APIs. Please visit the [Google Maps homepage](https://mapsplatform.google.com/) for more information.

## Install the Package

If you are building with .NET CLI tools then you can also use the following command:

```bash
dotnet add package GooglemapsSDK --version 1.0.0
```

You can also view the package at:
https://www.nuget.org/packages/GooglemapsSDK/1.0.0

## Test the SDK

The generated SDK also contain one or more Tests, which are contained in the Tests project. In order to invoke these test cases, you will need `NUnit 3.0 Test Adapter Extension` for Visual Studio. Once the SDK is complied, the test cases should appear in the Test Explorer window. Here, you can click `Run All` to execute these test cases.

## Initialize the API Client

**_Note:_** Documentation for the client can be found [here.](https://www.github.com/MuHamza30/google-maps-dotnet-sdk/tree/1.0.0/doc/client.md)

The following parameters are configurable for the API Client:

| Parameter | Type | Description |
|  --- | --- | --- |
| Environment | `Environment` | The API environment. <br> **Default: `Environment.Production`** |
| Timeout | `TimeSpan` | Http client timeout.<br>*Default*: `TimeSpan.FromSeconds(100)` |
| HttpClientConfiguration | [`Action<HttpClientConfiguration.Builder>`](https://www.github.com/MuHamza30/google-maps-dotnet-sdk/tree/1.0.0/doc/http-client-configuration-builder.md) | Action delegate that configures the HTTP client by using the HttpClientConfiguration.Builder for customizing API call settings.<br>*Default*: `new HttpClient()` |
| CustomQueryAuthenticationCredentials | [`CustomQueryAuthenticationCredentials`](https://www.github.com/MuHamza30/google-maps-dotnet-sdk/tree/1.0.0/doc/auth/custom-query-parameter.md) | The Credentials Setter for Custom Query Parameter |

The API client can be initialized as follows:

```csharp
using GoogleMapsPlatformCoreAPIs.Standard;
using GoogleMapsPlatformCoreAPIs.Standard.Authentication;

namespace ConsoleApp;

GoogleMapsPlatformCoreAPIsClient client = new GoogleMapsPlatformCoreAPIsClient.Builder()
    .CustomQueryAuthenticationCredentials(
        new CustomQueryAuthenticationModel.Builder(
            "key"
        )
        .Build())
    .Environment(GoogleMapsPlatformCoreAPIs.Standard.Environment.Production)
    .Build();
```

## Authorization

This API uses the following authentication schemes.

* [`apiKey (Custom Query Parameter)`](https://www.github.com/MuHamza30/google-maps-dotnet-sdk/tree/1.0.0/doc/auth/custom-query-parameter.md)

## List of APIs

* [Address Validation API](https://www.github.com/MuHamza30/google-maps-dotnet-sdk/tree/1.0.0/doc/controllers/address-validation-api.md)
* [Aerial View API](https://www.github.com/MuHamza30/google-maps-dotnet-sdk/tree/1.0.0/doc/controllers/aerial-view-api.md)
* [Directions API Legacy](https://www.github.com/MuHamza30/google-maps-dotnet-sdk/tree/1.0.0/doc/controllers/directions-api-legacy.md)
* [Distance Matrix API Legacy](https://www.github.com/MuHamza30/google-maps-dotnet-sdk/tree/1.0.0/doc/controllers/distance-matrix-api-legacy.md)
* [Elevation API](https://www.github.com/MuHamza30/google-maps-dotnet-sdk/tree/1.0.0/doc/controllers/elevation-api.md)
* [Geocoding API](https://www.github.com/MuHamza30/google-maps-dotnet-sdk/tree/1.0.0/doc/controllers/geocoding-api.md)
* [Geolocation API](https://www.github.com/MuHamza30/google-maps-dotnet-sdk/tree/1.0.0/doc/controllers/geolocation-api.md)
* [Places API Legacy](https://www.github.com/MuHamza30/google-maps-dotnet-sdk/tree/1.0.0/doc/controllers/places-api-legacy.md)
* [Places API](https://www.github.com/MuHamza30/google-maps-dotnet-sdk/tree/1.0.0/doc/controllers/places-api.md)
* [Roads API](https://www.github.com/MuHamza30/google-maps-dotnet-sdk/tree/1.0.0/doc/controllers/roads-api.md)
* [Routes API](https://www.github.com/MuHamza30/google-maps-dotnet-sdk/tree/1.0.0/doc/controllers/routes-api.md)
* [Street View API](https://www.github.com/MuHamza30/google-maps-dotnet-sdk/tree/1.0.0/doc/controllers/street-view-api.md)
* [Time Zone API](https://www.github.com/MuHamza30/google-maps-dotnet-sdk/tree/1.0.0/doc/controllers/time-zone-api.md)
* [Solar API](https://www.github.com/MuHamza30/google-maps-dotnet-sdk/tree/1.0.0/doc/controllers/solar-api.md)
* [Pollen API](https://www.github.com/MuHamza30/google-maps-dotnet-sdk/tree/1.0.0/doc/controllers/pollen-api.md)
* [Air Quality API](https://www.github.com/MuHamza30/google-maps-dotnet-sdk/tree/1.0.0/doc/controllers/air-quality-api.md)
* [Weather API](https://www.github.com/MuHamza30/google-maps-dotnet-sdk/tree/1.0.0/doc/controllers/weather-api.md)
* [Autocomplete](https://www.github.com/MuHamza30/google-maps-dotnet-sdk/tree/1.0.0/doc/controllers/autocomplete.md)

## SDK Infrastructure

### Configuration

* [HttpClientConfiguration](https://www.github.com/MuHamza30/google-maps-dotnet-sdk/tree/1.0.0/doc/http-client-configuration.md)
* [HttpClientConfigurationBuilder](https://www.github.com/MuHamza30/google-maps-dotnet-sdk/tree/1.0.0/doc/http-client-configuration-builder.md)
* [ProxyConfigurationBuilder](https://www.github.com/MuHamza30/google-maps-dotnet-sdk/tree/1.0.0/doc/proxy-configuration-builder.md)

### HTTP

* [HttpCallback](https://www.github.com/MuHamza30/google-maps-dotnet-sdk/tree/1.0.0/doc/http-callback.md)
* [HttpContext](https://www.github.com/MuHamza30/google-maps-dotnet-sdk/tree/1.0.0/doc/http-context.md)
* [HttpRequest](https://www.github.com/MuHamza30/google-maps-dotnet-sdk/tree/1.0.0/doc/http-request.md)
* [HttpResponse](https://www.github.com/MuHamza30/google-maps-dotnet-sdk/tree/1.0.0/doc/http-response.md)
* [HttpStringResponse](https://www.github.com/MuHamza30/google-maps-dotnet-sdk/tree/1.0.0/doc/http-string-response.md)

### Utilities

* [ApiException](https://www.github.com/MuHamza30/google-maps-dotnet-sdk/tree/1.0.0/doc/api-exception.md)
* [ApiHelper](https://www.github.com/MuHamza30/google-maps-dotnet-sdk/tree/1.0.0/doc/api-helper.md)

