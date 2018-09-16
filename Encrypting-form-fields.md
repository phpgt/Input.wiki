The PHP.Gt/Input library provides the ability to encrypt individual form fields in the browser, so it can be decrypted on the server by PHP. 

Why?
====

Using HTTPS is ample protection for securing data during transmission from unauthorised access. The purpose of encrypting form fields within the browser is to address one edge-case security attack vector: third party code accessing user input.

As standard, it is too easy for third party code to accidentally/maliciously log all input provided by the user. That's one reason why PHP.Gt/WebEngine replaces the `$_GET` and `$_POST` superglobals with this library. However, raw POST data is still available to all third party code by using the `php://input` stream.

Encrypting sensitive form fields before they are sent by the browser, such as credit card numbers, is one extra step to removing this one particular attack vector.

How?
====

1. Developer marks a field to be encrypted with the `data-secure` attribute.
2. PHP.Gt/Input generates a key/iv pair, storing to the session.
3. PHP.Gt/Input outputs AES encryption JavaScript to the body, with embedded key/iv pair.
4. PHP.Gt/Input outputs a plaintext phrase to a hidden input, also marked as data-secure, for later checking.
5. JavaScript listens on the form's submit event, encrypting the data-secure values before they are sent.
6. PHP.Gt/Input checks if the plaintext phrase is readable - if it is, encryption has failed and an exception is thrown.
7. PHP.Gt/Input decrypts the values, ready for constructing the main Input class with decrypted data.