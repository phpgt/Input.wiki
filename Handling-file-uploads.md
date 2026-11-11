The library wraps uploaded files in `FileUpload` objects so we can work with them consistently, regardless of how PHP shaped `$_FILES`.

## Reading one uploaded file

```php
$photo = $input->getFile("photo");
```

The result can be:

- `null` if the field was not submitted
- `FileUpload` if the upload succeeded
- `FailedFileUpload` if PHP received the field but the upload failed

That means it is worth checking the concrete type before moving the file:

```php
use GT\Input\InputData\Datum\FailedFileUpload;

$photo = $input->getFile("photo");

if($photo instanceof FailedFileUpload) {
	throw new RuntimeException($photo->getErrorMessage());
}

if($photo) {
	$photo->moveTo("data/photos/" . $photo->getOriginalName());
}
```

## Reading multiple uploaded files

For a field such as `<input type="file" name="gallery[]" multiple />`, use `getMultipleFile()`:

```php
foreach($input->getMultipleFile("gallery") as $name => $file) {
	$file->moveTo("data/gallery/$name");
}
```

The returned array is keyed by the original client filename.

## Inspecting upload metadata

`FileUpload` provides:

- `getOriginalName()`
- `getOriginalExtension()`
- `getMimeType()`
- `getSize()`
- `getRealPath()`
- `getFileInfo()`
- `getStream()`
- `getError()`
- `getClientFilename()`
- `getClientMediaType()`

Example:

```php
$document = $input->getFile("document");

if($document && !$document instanceof FailedFileUpload) {
	printf(
		"%s (%s, %d bytes)",
		$document->getOriginalName(),
		$document->getMimeType(),
		$document->getSize()
	);
}
```

## Moving an uploaded file

Use `moveTo()` to move the temporary upload into permanent storage:

```php
$photo->moveTo("data/avatar/user-42.jpg");
```

The method creates the target directory if it does not already exist.

Internally it still uses PHP's upload checks, so it will reject paths that do not refer to a real uploaded file and it will throw an exception if the move fails.

## Handling upload failures

`FailedFileUpload` carries the PHP upload error code and a readable message:

```php
if($file instanceof FailedFileUpload) {
	error_log($file->getErrorMessage());
}
```

This is useful when the field existed but PHP could not complete the upload because of size limits, missing temporary directories, interrupted uploads, or similar server-side problems.

Calling `moveTo()` on a `FailedFileUpload` throws `GT\Input\UploadedFileMoveException` with the original upload error code and a message explaining why PHP rejected the upload. For example, `UPLOAD_ERR_INI_SIZE` identifies the `upload_max_filesize` directive in `php.ini`, while `UPLOAD_ERR_FORM_SIZE` identifies the form's `MAX_FILE_SIZE` limit.

```php
use GT\Input\UploadedFileMoveException;

try {
	$file->moveTo("data/uploads/document.pdf");
}
catch(UploadedFileMoveException $exception) {
	error_log($exception->getMessage());
}
```

The exception also identifies the intended destination. The failed upload is rejected before creating directories or attempting a move. Unknown error codes receive a message containing the code.

PHP can report a size of zero and an empty temporary path for a rejected upload, so use the upload error code rather than comparing `getSize()` against the configured limit. Files that claim to be successful uploads but fail PHP's upload security check still throw `UploadedFileSecurityException`.


## When the whole request is too large

If a form exceeds PHP's `post_max_size`, PHP can discard both `$_POST` and `$_FILES`. There is no individual `FailedFileUpload` to inspect. Request metadata still commonly contains `CONTENT_LENGTH`, which can be compared with the configured request limit.

Pass that metadata explicitly, then validate inside the application's response error handler, before page logic or form processing:

```php
$input = new Input($get, $post, $files, server: $server);
$input->validatePostSize();
```

`validatePostSize()` throws `PostSizeExceededException` for an oversized multipart or URL-encoded POST. It extends Http's `HttpPayloadTooLarge`, so HTTP-aware error handling can respond with status `413` instead of treating it as an internal server error. The message identifies the request limit and asks the user to select smaller files. The read-only `limitBytes` and `contentLength` properties are available for application-specific error pages.

Constructing `Input` does not throw this exception. Validation is explicit so frameworks can first initialise their error handling, and can render an error page without rejecting the request repeatedly. WebEngine must pass its captured request metadata and call validation during normal response generation; reading globals directly is unsuitable because WebEngine protects them.

The content length is the declared size of the whole request, including fields, all files and multipart overhead. It is not an individual file's original size. An empty form alone does not prove a size error. Validation leaves requests alone when the length is unavailable or invalid, the limit is disabled, PHP's automatic POST reading is disabled, or the request is not a supported form POST.

Keep PHP's `display_errors` disabled when using application error pages: PHP can emit its own POST-size warning before application code runs. The integration tests use a real HTTP request with a deliberately small PHP limit and verify that the form has actually been discarded.

This does not handle a web server rejecting the request before forwarding it to PHP. See [PHP's post_max_size documentation](https://www.php.net/manual/en/ini.core.php#ini.post-max-size) for the PHP-level behaviour.

## A note on security

Treat client-provided filenames and MIME types as descriptive, not authoritative.

- Generate your own storage filenames when possible.
- Validate file contents if the application depends on a trusted format.
- Store uploads outside the public document root unless they are intended to be served directly.

---

If you want the low-level background for why this wrapper exists, see [[how PHP handles files]].
