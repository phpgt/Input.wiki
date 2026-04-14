`InputData` is the value object used throughout the library to represent a set of request parameters.

We get `InputData` from:

- `Input::getAll()`
- trigger callbacks
- selected subsets created through `select()` and `selectAllExcept()`

## What `InputData` can do

`InputData` implements:

- `ArrayAccess`
- `Iterator`
- `Countable`

So we can use it in familiar PHP ways:

```php
foreach($input->getAll() as $key => $value) {
	echo $key, ": ", $value, PHP_EOL;
}
```

```php
$data = $input->getAll();

if(isset($data["email"])) {
	echo $data["email"];
}

echo count($data);
```

## Type-safe getters also work here

Because `InputData` uses the same getter trait as `Input`, we can call the same typed methods on a selected subset:

```php
$input->when(["do" => "checkout"])
	->select("email", "postcode")
	->call(function($data) {
		$email = $data->getString("email");
		$postcode = $data->getString("postcode");
	});
```

## Checking presence and values

`InputData` provides:

- `contains($key)` to check whether the key exists
- `hasValue($key)` to check whether the key contains a non-empty value

```php
if($data->contains("referrer") && $data->hasValue("referrer")) {
	// Referrer exists and is not empty.
}
```

## Converting to a plain PHP array

Use `asArray()` when another part of the application expects a plain array:

```php
$payload = $input->getAll()->asArray();
```

Single values become strings, while multiple values become arrays of strings.

## Mutating `InputData`

There's support for adding and removing keys:

```php
$data = $input->getAll();
$data->remove("csrf");
```

That is mainly useful when we are preparing a sanitised or narrowed set of input for another layer of code. In most request-handling code, we should prefer selecting the right keys up front.

---

Next: [[Handling file uploads]]
