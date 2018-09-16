The PHP.Gt/Input library provides the ability to encrypt individual form fields in the browser, so it can be decrypted on the server by PHP. 

Why?
====

Using HTTPS is ample protection for securing data during transmission from unauthorised access. The purpose of encrypting form fields within the browser is to address one edge-case security attack vector: third party code accessing user input.

As standard, it is too easy for third party code to accidentally/maliciously log all input provided by the user. That's one reason why PHP.Gt/WebEngine replaces the `$_GET` and `$_POST` superglobals with this library. However, raw POST data is still available to all third party code by using the `php://input` stream.

Encrypting sensitive form fields before they are sent by the browser, such as credit card numbers, is one extra step to removing this one particular attack vector.

How?
====

