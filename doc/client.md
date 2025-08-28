
# Client Class Documentation

The following parameters are configurable for the API Client:

| Parameter | Type | Description |
|  --- | --- | --- |
| Environment | `Environment` | The API environment. <br> **Default: `Environment.Production`** |
| Timeout | `TimeSpan` | Http client timeout.<br>*Default*: `TimeSpan.FromSeconds(100)` |
| HttpClientConfiguration | [`Action<HttpClientConfiguration.Builder>`](../doc/http-client-configuration-builder.md) | Action delegate that configures the HTTP client by using the HttpClientConfiguration.Builder for customizing API call settings.<br>*Default*: `new HttpClient()` |
| CustomQueryAuthenticationCredentials | [`CustomQueryAuthenticationCredentials`](auth/custom-query-parameter.md) | The Credentials Setter for Custom Query Parameter |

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

## Google Maps Platform – Core APIsClient Class

The gateway for the SDK. This class acts as a factory for the Controllers and also holds the configuration of the SDK.

### Controllers

| Name | Description |
|  --- | --- |
| AddressValidationAPIController | Gets AddressValidationAPIController controller. |
| AerialViewAPIController | Gets AerialViewAPIController controller. |
| DirectionsAPILegacyController | Gets DirectionsAPILegacyController controller. |
| DistanceMatrixAPILegacyController | Gets DistanceMatrixAPILegacyController controller. |
| ElevationAPIController | Gets ElevationAPIController controller. |
| GeocodingAPIController | Gets GeocodingAPIController controller. |
| GeolocationAPIController | Gets GeolocationAPIController controller. |
| AutocompleteController | Gets AutocompleteController controller. |
| PlacesAPILegacyController | Gets PlacesAPILegacyController controller. |
| PlacesAPIController | Gets PlacesAPIController controller. |
| RoadsAPIController | Gets RoadsAPIController controller. |
| RoutesAPIController | Gets RoutesAPIController controller. |
| StreetViewAPIController | Gets StreetViewAPIController controller. |
| TimeZoneAPIController | Gets TimeZoneAPIController controller. |
| SolarAPIController | Gets SolarAPIController controller. |
| PollenAPIController | Gets PollenAPIController controller. |
| AirQualityAPIController | Gets AirQualityAPIController controller. |
| WeatherAPIController | Gets WeatherAPIController controller. |

### Properties

| Name | Description | Type |
|  --- | --- | --- |
| HttpClientConfiguration | Gets the configuration of the Http Client associated with this client. | [`IHttpClientConfiguration`](../doc/http-client-configuration.md) |
| Timeout | Http client timeout. | `TimeSpan` |
| Environment | Current API environment. | `Environment` |
| CustomQueryAuthenticationCredentials | Gets the credentials to use with CustomQueryAuthentication. | [`ICustomQueryAuthenticationCredentials`](auth/custom-query-parameter.md) |

### Methods

| Name | Description | Return Type |
|  --- | --- | --- |
| `GetBaseUri(Server alias = Server.Server1)` | Gets the URL for a particular alias in the current environment and appends it with template parameters. | `string` |
| `ToBuilder()` | Creates an object of the Google Maps Platform – Core APIsClient using the values provided for the builder. | `Builder` |

## Google Maps Platform – Core APIsClient Builder Class

Class to build instances of Google Maps Platform – Core APIsClient.

### Methods

| Name | Description | Return Type |
|  --- | --- | --- |
| `HttpClientConfiguration(Action<`[`HttpClientConfiguration.Builder`](../doc/http-client-configuration-builder.md)`> action)` | Gets the configuration of the Http Client associated with this client. | `Builder` |
| `Timeout(TimeSpan timeout)` | Http client timeout. | `Builder` |
| `Environment(Environment environment)` | Current API environment. | `Builder` |
| `CustomQueryAuthenticationCredentials(Action<CustomQueryAuthenticationModel.Builder> action)` | Sets credentials for CustomQueryAuthentication. | `Builder` |

