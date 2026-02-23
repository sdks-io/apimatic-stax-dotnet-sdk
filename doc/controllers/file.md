# File

File management

```csharp
FileApi fileApi = client.FileApi;
```

## Class Name

`FileApi`

## Methods

* [Get Files](../../doc/controllers/file.md#get-files)
* [Post File](../../doc/controllers/file.md#post-file)
* [Get File Tags](../../doc/controllers/file.md#get-file-tags)
* [Get File](../../doc/controllers/file.md#get-file)
* [Put File](../../doc/controllers/file.md#put-file)
* [Delete File](../../doc/controllers/file.md#delete-file)


# Get Files

```csharp
GetFilesAsync()
```

## Response Type

`Task`

## Example Usage

```csharp
try
{
    await fileApi.GetFilesAsync();
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```


# Post File

```csharp
PostFileAsync(
    FileStreamInfo file = null,
    string tag = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `file` | `FileStreamInfo` | Form, Optional | - |
| `tag` | `string` | Form, Optional | - |

## Response Type

`Task`

## Example Usage

```csharp
string tag = "string";
try
{
    await fileApi.PostFileAsync(
        null,
        tag
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```


# Get File Tags

```csharp
GetFileTagsAsync()
```

## Response Type

`Task`

## Example Usage

```csharp
try
{
    await fileApi.GetFileTagsAsync();
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```


# Get File

```csharp
GetFileAsync(
    Guid id)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `Guid` | Template, Required | - |

## Response Type

`Task`

## Example Usage

```csharp
Guid id = new Guid("dd3c3b8c-5e0e-41ac-95be-dc0a109c6df0");
try
{
    await fileApi.GetFileAsync(id);
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```


# Put File

```csharp
PutFileAsync(
    Guid id)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `Guid` | Template, Required | - |

## Response Type

`Task`

## Example Usage

```csharp
Guid id = new Guid("c5cb4536-371a-4267-8b35-d4657799c4d4");
try
{
    await fileApi.PutFileAsync(id);
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```


# Delete File

```csharp
DeleteFileAsync(
    Guid id)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `Guid` | Template, Required | - |

## Response Type

`Task`

## Example Usage

```csharp
Guid id = new Guid("8c88111b-bb59-444a-b21c-0808b5858d1b");
try
{
    await fileApi.DeleteFileAsync(id);
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```

