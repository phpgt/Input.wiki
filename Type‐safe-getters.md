The `Input` class has type-safe getter functions assigned to it via the `InputValueGetter` trait:

- `getString(string $key):?string`
- `getMultipleString(string $key):array<string>`
- `getInt(string $key):?int`
- `getMultipleInt(string $key):array<int>`
- `getFloat(string $key):?float`
- `getMultipleFloat(string $key):array<float>`
- `getBool(string $key):?bool`
- `getMultipleBool(string $key):array<bool>`
- `getFile(string $key):?FileUpload`
- `getMultipleFile(string $key):array<FileUpload>`
- `getDateTime(string $key):?DateTimeInterface`
- `getMultipleDateTime(string $key):array<DateTimeInterface>`

