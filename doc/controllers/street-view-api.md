# Street View API

```csharp
StreetViewAPIController streetViewAPIController = client.StreetViewAPIController;
```

## Class Name

`StreetViewAPIController`

## Methods

* [Street View](../../doc/controllers/street-view-api.md#street-view)
* [Street View Metadata](../../doc/controllers/street-view-api.md#street-view-metadata)


# Street View

The Street View Static API lets you embed a static (non-interactive) Street View panorama or thumbnail into your web page, without the use of JavaScript. The viewport is defined with URL parameters sent through a standard HTTP request, and is returned as a static image.

```csharp
StreetViewAsync(
    string size,
    string accept)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `size` | `string` | Query, Required | (Required) Specifies the output size of the image in pixels. Size is specified as `{width}x{height}` - for example, `size=600x400` returns an image 600 pixels wide, and 400 high. |
| `accept` | `string` | Header, Required | - |

## Response Type

`Task<string>`

## Example Usage

```csharp
string size = "<string>";
string accept = "image/*";
try
{
    string result = await streetViewAPIController.StreetViewAsync(
        size,
        accept
    );
}
catch (ApiException e)
{
    // TODO: Handle exception here
    Console.WriteLine(e.Message);
}
```

## Example Response

```
"sint cillum"
```


# Street View Metadata

The Street View Static API metadata requests provide data about Street View panoramas. Using the metadata, you can find out if a Street View image is available at a given location, as well as getting programmatic access to the latitude and longitude, the panorama ID, the date the photo was taken, and the copyright information for the image. Accessing this metadata allows you to customize error behavior in your application.

```csharp
StreetViewMetadataAsync(
    string accept)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `accept` | `string` | Header, Required | - |

## Response Type

[`Task<Models.M200OK44>`](../../doc/models/m200-ok44.md)

## Example Usage

```csharp
string accept = "application/json";
try
{
    M200OK44 result = await streetViewAPIController.StreetViewMetadataAsync(accept);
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
  "copyright": "© Google",
  "date": "2014-04",
  "location": {
    "lat": 46.41434210086409,
    "lng": 10.01400595356193
  },
  "pano_id": "vPnURflnc8AZu5NMLYRddw",
  "status": "OK"
}
```

