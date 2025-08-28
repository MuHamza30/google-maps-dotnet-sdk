# Pollen API

```csharp
PollenAPIController pollenAPIController = client.PollenAPIController;
```

## Class Name

`PollenAPIController`

## Methods

* [Get Forecast](../../doc/controllers/pollen-api.md#get-forecast)
* [Get Heatmap Tiles](../../doc/controllers/pollen-api.md#get-heatmap-tiles)


# Get Forecast

The [forecast](https://developers.google.com/maps/documentation/pollen/reference/rest/v1/forecast) endpoint provides up to 5 days of daily pollen information. You can control the following information that is shown to users:

- Number of forecast days

- Language code for translated fields

- Response page size

- Detailed information about a given area's plants and their allergenic potential

```csharp
GetForecastAsync(
    string locationLongitude,
    string locationLatitude,
    string days)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `locationLongitude` | `string` | Query, Required | Required. The longitude from which the API searches for pollen forecast data. |
| `locationLatitude` | `string` | Query, Required | Required. The latitude from which the API searches for pollen forecast data. |
| `days` | `string` | Query, Required | Required. A number that indicates how many forecast days to request (minimum value 1, maximum value is 5). |

## Response Type

`Task<dynamic>`

## Example Usage

```csharp
string locationLongitude = "<number>";
string locationLatitude = "<number>";
string days = "<integer>";
try
{
    dynamic result = await pollenAPIController.GetForecastAsync(
        locationLongitude,
        locationLatitude,
        days
    );
}
catch (ApiException e)
{
    // TODO: Handle exception here
    Console.WriteLine(e.Message);
}
```


# Get Heatmap Tiles

The [heatmapTiles](https://developers.google.com/maps/documentation/pollen/reference/rest/v1/mapTypes.heatmapTiles/lookupHeatmapTile) endpoint provides pollen-related heatmaps through tile overlay. A tile overlay is a collection of image tiles that can be displayed on top of Google Maps. Each image tile is 256 x 256 pixels.

The tile overlay is a grid assembled from a collection of tiles, each assigned (`X`,`Y`) coordinates. The tile with coordinates (0,0) is always at the northwest corner of the map. The `X` values increase from west to east, while the `Y` values increase from north to south.

The `zoom level` determines how large or small the contents of a map appear in a map view. The tile grid size is determined by scaling the `X` and `Y` coordinates exponentially by the zoom level.

```csharp
GetHeatmapTilesAsync()
```

## Response Type

`Task<dynamic>`

## Example Usage

```csharp
try
{
    dynamic result = await pollenAPIController.GetHeatmapTilesAsync();
}
catch (ApiException e)
{
    // TODO: Handle exception here
    Console.WriteLine(e.Message);
}
```

