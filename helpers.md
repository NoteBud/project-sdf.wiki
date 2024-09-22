# Global

This is the documentation for the Global Helper in NoteBud\SDF.

## Introduction

Global helper is a collection of functions that are used globally in the application.
It stores constants, global functions, global variables and loaders that are used throughout the application.

## Functions

### is_url

**Arguments**:

- url: string

**Returns**: boolean

This function is used to check if the given string is a valid URL.

### is_email

**Arguments**:

- email: string

**Returns**: boolean

This function is used to check if the given string is a valid email.

### is_json

**Arguments**:

- json: string

**Returns**: boolean

This function is used to check if the given string is a valid JSON.

### is_base64

**Arguments**:

- base64: string

**Returns**: boolean

This function is used to check if the given string is a valid base64 encoded string.

### is_serialized

**Arguments**:

- serialized: string

**Returns**: boolean

This function is used to check if the given string is a valid serialized string.

### read_file

**Arguments**:

- file: string

**Returns**: string

This function is used to read the contents of a file.

### write_file

**Arguments**:

- file: string

This function is used to write data to a file.

### append_file

**Arguments**:

- file: string

This function is used to append data to a file.

### delete_file

**Arguments**:

- file: string

This function is used to delete a file.

### upload_file

**Arguments**:

- file: string

This function is used to upload a file.

### download_file

**Arguments**:

- file: string

This function is used to download a file.

### create_directory

**Arguments**:

- directory: string

This function is used to create a directory.

### delete_directory

**Arguments**:

- directory: string

This function is used to delete a directory.

### list_directory

**Arguments**:

- directory: string

**Returns**: array

This function is used to list the contents of a directory.

### directory_exists

**Arguments**:

- directory: string

**Returns**: boolean

This function is used to check if a directory exists.

### unsafe_load_core

Loads core loader.

### load_view

**Arguments**:

- name: string
- data: array|object
- directory: string

**Returns**: string

This function is used to load a view.

### load_library

**Arguments**:

- name: string
- params: array
- directory: string

This function is used to load a library.

### load_model

**Arguments**:

- name: string
- params: array
- directory: string

This function is used to load a model.

### load_helper

**Arguments**:

- name: string
- params: array
- directory: string

This function is used to load a helper.

### load_file

**Arguments**:

- file: string
- directory: string

This function is used to load a file.

### load_config

**Arguments**:

- name: string
- directory: string

This function is used to load a config.

## Conclusion

This is the documentation for the Global Helper in NoteBud\SDF. The Global Helper is a collection of functions that are used globally in the application. It stores constants, global functions, global variables and loaders that are used throughout the application. The Global Helper provides functions to check if a string is a valid URL, email, JSON, base64 encoded string, or serialized string. It also provides functions to read, write, append, delete, upload, download, create, delete, list directories, and check if a directory exists. The Global Helper also provides functions to load views, libraries, models, helpers, files, and configs. The Global Helper is an essential part of the NoteBud\SDF framework and is used in many parts of the application.

---

# Encryption

This is the documentation for the Encryption Helper in NoteBud\SDF.

## Introduction

Encryption helps you to encrypt and decrypt data. You can use the encryption helper to encrypt and decrypt data in your
application.

NoteBud uses the AES-256-CBC encryption algorithm to encrypt most of the data, when it comes to passwords,
we prefer bcrypt. As you can see, these algorithms are proven to be secure by mathematical functions.

Also, we use salted version of sha256 method, developers may prefer to use this method for hashing the data.
But it's not recommended to use this method for passwords.

## Functions

### securePasswordHash

**Arguments**:

- password: string

**Returns**: string

This function is used to hash the password securely.
It uses the bcrypt algorithm to hash the password.

### verifyPasswordHash

> Requires openssl extension to be enabled.

**Arguments**:

- password: string
- hash: string

**Returns**: boolean

This function is used to verify the password hash.
It uses the bcrypt algorithm to verify the password hash.

### encryptData

**Arguments**:

- data: string
- encryptionKey: string

**Returns**: string

> Dependents on openssl random psuedo bytes function.

This function is used to encrypt the data.
It uses the AES-256-CBC algorithm to encrypt the data.

### decryptData

**Arguments**:

- encryptedData: string
- encryptionKey: string

**Returns**: string

This function is used to decrypt the data.
It uses the AES-256-CBC algorithm to decrypt the data.

### generateEncryptionKey

**Arguments**:

- length: int

**Returns**: string

This function is used to generate an encryption key.
It generates a random encryption key of the specified length.

### generateSaltedHash

**Arguments**:

- data: string
- salt: string

**Returns**: string

This function is used to generate a salted hash.
It uses the sha256 algorithm to generate the hash.

### verifySaltedHash

**Arguments**:

- data: string
- hash: string
- salt: string

**Returns**: boolean

This function is used to verify the salted hash.
It uses the sha256 algorithm to verify the hash.

## Conclusion

Encryption is an important aspect of security in any application.
With NoteBud, you can easily encrypt and decrypt data using the encryption helper.

---

# Provider

This is the documentation for the Provider Helper in NoteBud\SDF.

## Introduction

Providers are used to provide a specific service to the application.
These services can be anything from database connections to encryption services.
use arrow functions to provide the service, so that we can delay the
instantiation of the service until it is actually needed.
Thus, we can avoid unnecessary instantiation of services.

## Functions

### provide

**Arguments**:

- provider: string
- ...args: any

**Returns**: any

This function is used to provide a specific service to the application.
It takes the name of the provider and any additional arguments that are required by the provider.
It returns the service provided by the provider.

## Conclusion

Providers are a great way to provide services to the application.
They allow us to delay the instantiation of services until they are actually needed.

---

# String

This is the documentation for the String Helper in NoteBud\SDF.

## Introduction

String helper is a collection of functions that are used to manipulate strings in the application.
It provides functions to manuplate strings, checkers and validators.

## Functions

### toCamelCase

**Arguments**:

- string: string

**Returns**: string

This function is used to convert a string to camel case.
For example, `hello_world` will be converted to `helloWorld`.

### toSnakeCase

**Arguments**:

- string: string

**Returns**: string

This function is used to convert a string to snake case.
For example, `helloWorld` will be converted to `hello_world`.

### truncateString

**Arguments**:

- string: string
- limit: number
- ellipsis: string

**Returns**: string

This function is used to truncate a string to a specified length.
If the string is longer than the specified length, it will be truncated and an ellipsis will be added at the end.
For example, `truncateString('hello world', 5, '...')` will return `hello...`.

### removeNonAlphaNumeric

**Arguments**:

- string: string

**Returns**: string

This function is used to remove all non-alphanumeric characters from a string.
For example, `removeNonAlphaNumeric('hello world!')` will return `helloworld`.

### reverseString

**Arguments**:

- string: string

**Returns**: string

This function is used to reverse a string.
For example, `reverseString('hello world')` will return `dlrow olleh`.

### createSlug

**Arguments**:

- string: string

**Returns**: string

This function is used to create a slug from a string.
For example, `createSlug('Hello World')` will return `hello-world`.

### removeStopWords

**Arguments**:

- string: string
- stopWords: string[]

**Returns**: string

This function is used to remove stop words from a string.
Stop words are common words that are filtered out before or after processing of natural language data.
For example, `removeStopWords('hello world', ['hello'])` will return `world`.

### seoTitleLimit

**Arguments**:

- title: string
- maxLength: number

**Returns**: string

This function is used to limit the length of a title for SEO purposes.

### sanitizeForOutput

**Arguments**:

- string: string

**Returns**: string

This function is used to sanitize a string for output.
It removes any HTML tags and entities from the string.

### sanitizeForSQL

**Arguments**:

- string: string
- connection: mixed
- mode: int

**Returns**: string

This function is used to sanitize a string for SQL queries.
It escapes special characters in the string to prevent SQL injection attacks.

Has support for multiple drivers and modes, for example, `sanitizeForSQL('hello world', $connection, 1)`.
The mode can be `0` for string, `1` for PDO, `2` for Mysqli.

### generateSecureToken

**Arguments**:

- length: int

**Returns**: string

This function is used to generate a secure token of a specified length using random bytes.
It is useful for generating secure tokens for authentication and other purposes.
It is not recommended to use, prefer encryption methods to generate tokens.

### isValidEmail

**Arguments**:

- email: string

**Returns**: boolean

This function is used to check if an email address is valid.
It checks if the email address has a valid format.

### getUserIP

**Arguments**:

- none

**Returns**: string

This function is used to get the IP address of the user.

### isValidIPv4

**Arguments**:

- ip: string

**Returns**: boolean

This function is used to check if an IPv4 address is valid.
It checks if the IPv4 address has a valid format.

### isValidIPv6

**Arguments**:

- ip: string

**Returns**: boolean

This function is used to check if an IPv6 address is valid.
It checks if the IPv6 address has a valid format.

### isPrivateIP

**Arguments**:

- ip: string

**Returns**: boolean

This function is used to check if an IP address is a private IP address.
Private IP addresses are reserved for use in private networks and are not routable on the public internet.

### getIPVersion

**Arguments**:

- ip: string

**Returns**: number

This function is used to get the version of an IP address.

## Conclusion

String helper provides a collection of functions to manipulate strings in the application.
