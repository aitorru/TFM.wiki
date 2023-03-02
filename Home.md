# RustyCrypto FFI API

RustyCrypto is a library that provides hash and crypto utilities through a Foreign Function Interface (FFI) for Rust programming language. This library can be used from other programming languages like TypeScript or JavaScript through the Deno runtime environment.

The RustyCrypto class exposes three methods for hash and encryption operations: `hash()`, `verify()` and `secretbox()`. It also has a constructor that initializes the library by loading the corresponding dynamic library based on the platform it's running on.
Usage

To use RustyCrypto in your TypeScript or JavaScript project, you first need to install the Deno runtime environment. Once installed, you can import the RustyCrypto class from a TypeScript file:

```typescript

import RustyCrypto from "./RustyCrypto.ts";
```

Then you can create an instance of the RustyCrypto class and use its methods:

```typescript

const rc = new RustyCrypto();
const hash = await rc.hash("password", 10);
console.log(hash);
```

The `hash()` method takes an input string and a cost parameter (optional) and returns a Promise that resolves to a hashed string. The `verify()` method takes a password and a hash and returns a Promise that resolves to a boolean indicating whether the password matches the hash. The secretbox() method takes a secret key, a nonce, and a message and returns a Promise that resolves to an encrypted string.

You should always call the `close()` method of the RustyCrypto instance when you are done using it.
Implementation

The RustyCrypto class uses Deno's DynamicLibrary to load the dynamic library file corresponding to the current platform. It then calls the functions exported by the library through the symbols property of the DynamicLibrary instance.

The `hash()` method encodes the input string to a buffer, calls the `hash()` function from the library with the buffer and cost parameters, and returns the resulting hash as a string.

The `verify()` method encodes the password and hash strings to buffers, calls the `verify()` function from the library with the buffers, and returns a boolean indicating whether the password matches the hash.

The `secretbox()` method encodes the secret key, nonce, and message strings to buffers, calls the `_secret_box()` function from the library with the buffers, and returns the resulting encrypted string.

All the methods of the RustyCrypto class handle errors by throwing an exception with an error message indicating that the library is closed if the instance property is `null`.