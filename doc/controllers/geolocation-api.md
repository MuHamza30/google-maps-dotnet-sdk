# Geolocation API

```csharp
GeolocationAPIController geolocationAPIController = client.GeolocationAPIController;
```

## Class Name

`GeolocationAPIController`


# Geolocate

Geolocation API returns a location and accuracy radius based on information about cell towers and WiFi nodes that the mobile client can detect. This document describes the protocol used to send this data to the server and to return a response to the client.

Communication is done over HTTPS using POST. Both request and response are formatted as JSON, and the content type of both is `application/json`.

You must specify a key in your request, included as the value of a`key` parameter. A `key` is your application's  API key. This key identifies your application for purposes of quota management. Learn how to [get a key](https://developers.google.com/maps/documentation/geolocation/get-api-key).

```csharp
GeolocateAsync(
    string accept,
    Models.Geolocaterequest body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `accept` | `string` | Header, Required | - |
| `body` | [`Geolocaterequest`](../../doc/models/geolocaterequest.md) | Body, Required | - |

## Response Type

[`Task<Models.M200OK14>`](../../doc/models/m200-ok14.md)

## Example Usage

```csharp
string accept = "application/json";
Geolocaterequest body = new Geolocaterequest
{
    HomeMobileCountryCode = "<integer>",
    HomeMobileNetworkCode = "<integer>",
    RadioType = "<string>",
    Carrier = "<string>",
    ConsiderIp = "<string>",
    CellTowers = new List<CellTower>
    {
        new CellTower
        {
            CellId = "<integer>",
            LocationAreaCode = "<integer>",
            MobileCountryCode = "<integer>",
            MobileNetworkCode = "<integer>",
            Age = "<integer>",
            SignalStrength = "<number>",
            TimingAdvance = "<number>",
        },
        new CellTower
        {
            CellId = "<integer>",
            LocationAreaCode = "<integer>",
            MobileCountryCode = "<integer>",
            MobileNetworkCode = "<integer>",
            Age = "<integer>",
            SignalStrength = "<number>",
            TimingAdvance = "<number>",
        },
    },
    WifiAccessPoints = new List<WifiAccessPoint>
    {
        new WifiAccessPoint
        {
            MacAddress = "<string>",
            SignalStrength = "<integer>",
            SignalToNoiseRatio = "<integer>",
            Age = "<integer>",
            Channel = "<integer>",
        },
        new WifiAccessPoint
        {
            MacAddress = "<string>",
            SignalStrength = "<integer>",
            SignalToNoiseRatio = "<integer>",
            Age = "<integer>",
            Channel = "<integer>",
        },
    },
};

try
{
    M200OK14 result = await geolocationAPIController.GeolocateAsync(
        accept,
        body
    );
}
catch (ApiException e)
{
    // TODO: Handle exception here
    Console.WriteLine(e.Message);
}
```

## Example Response *(as JSON)*

```json
{
  "location": {
    "lat": 37.421925,
    "lng": -122.0841293
  },
  "accuracy": 30
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad Request | [`M400BADREQUESTException`](../../doc/models/m400-badrequest-exception.md) |
| 404 | Not Found | [`M404NOTFOUNDException`](../../doc/models/m404-notfound-exception.md) |

