# File

This library provides functions to work with files.

## Introduction

File library provides a better interface to work with files.
It can handle normal i/o operations as well as downloading files from remote locations, handling upload operations and even more.
It has a simple and easy to use structure.

## Functions

### open

**Arguments**:

- path: string
- mode: string

**Returns**: boolean

Open is a function that opens a file and reads its content
It takes two arguments, the path to the file and the mode in which the file should be opened.
If path starts with `http://` or `https://`, it will download the file from the remote location.
If the file is not found, it will return false.

### write

**Arguments**:

- path: string
- content: string

**Returns**: boolean

Write is a function that writes content to a file.
It takes two arguments, the path to the file and the content to be written.
If the file is not found, it will return false.

### upload

**Arguments**:

- path: string
- key: string

**Returns**: boolean

Upload is a function that handles incoming file uploads.
It takes two arguments, the path to the file and the key of the file in the request.
If the file is not found, it will return false.

File should be uploaded using `multipart/form-data` encoding.
Also it supports multiple file uploads.

### download

**Arguments**:

- url: string
- path: string

**Returns**: boolean

Download is a function that downloads a file from a remote location.
It takes two arguments, the url of the file and the path where the file should be saved.
If the file is not found, it will return false.

### Copy

**Arguments**:

- source: string
- destination: string

**Returns**: boolean

Copy is a function that copies a file from one location to another.
It takes two arguments, the source path of the file and the destination path where the file should be copied.
If the file is not found, it will return false.

### Move

**Arguments**:

- source: string
- destination: string

**Returns**: boolean

Move is a function that moves a file from one location to another.
It takes two arguments, the source path of the file and the destination path where the file should be moved.
If the file is not found, it will return false.

### Delete

**Arguments**:

- path: string

**Returns**: boolean

Delete is a function that deletes a file.
It takes one argument, the path of the file to be deleted.
If the file is not found, it will return false.

### Create

**Arguments**:

- $path: string

**Returns**: boolean

Create is a function that creates a file.
It takes one argument, the path of the file to be created.

### Read

**Arguments**:

- path: string

**Returns**: string

Read is a function that reads the content of a file.
It takes one argument, the path of the file to be read.

### Info

**Arguments**:

- path: string

**Returns**: string

Info is a function that returns information about a file.
It takes one argument, the path of the file.

### Mime

**Arguments**:

- path: string

**Returns**: string

Mime is a function that returns the mime type of a file.

### Extension

**Arguments**:

- path: string

**Returns**: string

Extension is a function that returns the extension of a file.

### Permissions

**Arguments**:

- path: string

**Returns**: string

Permissions is a function that returns the permissions of a file.

### Compress

**Arguments**:

- source: string
- destination: string

**Returns**: boolean

Compress is a function that compresses a file.
It takes two arguments, the source path of the file and the destination path where the file should be compressed.

### Extract

**Arguments**:

- source: string
- destination: string

**Returns**: boolean

Extract is a function that extracts a compressed file.
It takes two arguments, the source path of the file and the destination path where the file should be extracted.

### Hash

**Arguments**:

- path: string
- algo: string

**Returns**: string

Hash is a function that hashes a file.
It takes two arguments, the path of the file and the algorithm to be used.

### Checksum

**Arguments**:

- path: string
- algo: string

**Returns**: string

Checksum is a function that calculates the checksum of a file.

### Compare

**Arguments**:

- path1: string
- path2: string

**Returns**: boolean

Compare is a function that compares two files.

## Conclusion

Providers are a great way to provide services to the application.
They allow us to delay the instantiation of services until they are actually needed.

---

# Flash

The Flash library provides functionality for creating and managing flash messages in the SDF framework.

## Namespace

`SDF\Library`

## Classes

### Flash

#### Properties

- `protected static array $flash`: Temporary storage for flash messages.
- `public static array $allowedTypes`: Allowed types of flash messages ("info", "success", "warning", "error").

#### Methods

- `__construct()`: Initializes the session and creates a flash key if it doesn't exist.
- `static load(Message $message): void`: Adds a new flash message to the storage.
- `static dispose(string $type = ""): array`: Retrieves and removes flash messages. If a type is specified, only messages of that type are returned.
- `protected static save(): void`: Saves flash messages to the session.

### Message

#### Properties

- `public string $message`: The content of the flash message.
- `public string $type`: The type of the flash message (default: "info").
- `public string $icon`: An optional icon for the message.
- `public string $title`: An optional title for the message.
- `public string $subtitle`: An optional subtitle for the message.
- `public string $link`: An optional link associated with the message.
- `public string $linkText`: The text for the optional link.
- `public bool $persistent`: Whether the message should persist after being displayed (default: false).
- `public int $dismissTimeout`: The timeout in milliseconds before the message is automatically dismissed (default: 5000).

#### Methods

- `__construct(...)`: Creates a new Message instance with the specified properties.

## Usage Example

```php
use SDF\Library\Flash;
use SDF\Library\Flash\Message;

// Create a new flash message
$message = new Message("Operation successful!", "success", "", "Success", "Your changes have been saved.");
Flash::load($message);

// Retrieve and display flash messages
$messages = Flash::dispose();
foreach ($messages as $msg) {
    echo $msg->message;
}
```

This library provides a flexible way to create and manage flash messages for user feedback in your application.

---

# Logger

The Logger library provides functionality for logging messages with different severity levels in the SDF framework.

## Namespace
`SDF\Library`

## Classes

### Logger

#### Properties

- `protected static array $logs`: Storage for log messages.
- `protected static array $allowedTypes`: Allowed types of log messages (0: "info", 1: "notice", 2: "warning", 3: "error").

#### Methods

- `__construct()`: Initializes the Logger (currently empty).
- `static set(Log $message): void`: Adds a new log message to the storage.
- `static get(int $timestamp = -1, int $type = -1): array`: Retrieves log messages, optionally filtered by timestamp and/or type.
- `static clear(): void`: Clears all stored log messages.
- `protected static format(string $message, string $type): string`: Formats a log message (internal use).
- `protected static log(Log $message, int $type): void`: Internal method to add a log message.
- `static info(string $message): void`: Logs an info message.
- `static notice(string $message): void`: Logs a notice message.
- `static warning(string $message): void`: Logs a warning message.
- `static error(string $message): void`: Logs an error message.
- `static debug(string $message): void`: Logs a debug message (stored as info).
- `static critical(string $message): void`: Logs a critical message (stored as error).

### Log

#### Properties

- `public string $message`: The content of the log message.
- `public string $type`: The type of the log message.
- `public int $time`: The timestamp of when the log was created.

#### Methods

- `__construct(string $message, string $type, int $time)`: Creates a new Log instance.
- `__toString()`: Returns a formatted string representation of the log message.

## Usage Example

```php
use SDF\Library\Logger;

// Log different types of messages
Logger::info("Application started");
Logger::warning("Low disk space");
Logger::error("Database connection failed");

// Retrieve all log messages
$allLogs = Logger::get();

// Retrieve only error messages
$errorLogs = Logger::get(type: 3);

// Clear all logs
Logger::clear();
```

This library provides a simple way to log messages with different severity levels and retrieve them as needed for debugging or monitoring purposes.

---

# Mailer

The Mailer library provides functionality for sending emails with attachments in the SDF framework.

## Namespace
`SDF\Library`

## Class: Mailer

### Properties

- `private string $to`: The recipient's email address.
- `private string $subject`: The subject of the email.
- `private string $htmlMessage`: The HTML content of the email.
- `private string $plainMessage`: The plain text content of the email.
- `private string $from`: The sender's email address.
- `private array $headers`: Additional email headers.
- `private array $attachments`: File paths of attachments to be included in the email.

### Methods

- `__construct(string $to, string $subject, string $htmlMessage, string $plainMessage = "", string $from = "")`: Creates a new Mailer instance.
- `addHeader(string $header): void`: Adds a custom header to the email.
- `setFrom(string $from): void`: Sets the "From" address for the email.
- `addAttachment(string $filePath): void`: Adds a file attachment to the email.
- `private isValidEmail(string $email): bool`: Validates an email address.
- `send(): string`: Sends the email and returns a status message.

## Usage Example

```php
use SDF\Library\Mailer;

$mailer = new Mailer(
    "recipient@example.com",
    "Test Email",
    "<h1>Hello, World!</h1><p>This is a test email.</p>",
    "Hello, World! This is a test email.",
    "sender@example.com"
);

$mailer->addAttachment("/path/to/attachment.pdf");
$result = $mailer->send();

echo $result; // "Email sent successfully to recipient@example.com" or error message
```

## Features

- Supports both HTML and plain text email content.
- Allows adding custom headers.
- Supports file attachments.
- Validates email addresses.
- Uses PHP's built-in `mail()` function for sending emails.
- Integrates with the Logger library for logging email sending results.

## Notes

- Ensure that your PHP environment is properly configured to send emails.
- The library uses `mime_content_type()` function, which might require additional PHP extensions.
- Large attachments may impact email delivery performance.

This Mailer library provides a convenient way to send emails with attachments from your SDF-based application.

---

# Session

The Session library provides functionality for managing PHP sessions in the SDF framework.

## Namespace

`SDF\Library`

## Class: Session

### Properties

- `protected static array $session`: Stores the current session data.
- `protected static array $temp`: Temporary storage for session modifications.

### Methods

- `__construct()`: Initializes the session.
- `static init(): void`: Initializes or resumes the PHP session.
- `static set(string $key, $value): void`: Sets a session value.
- `static get(string $key)`: Retrieves a session value.
- `static remove(string $key): void`: Removes a session value.
- `static has(string $key): bool`: Checks if a session key exists.
- `static save(): void`: Saves the temporary session data to the actual session.
- `static destroy(): void`: Destroys the current session.
- `static reinstiate(): void`: Regenerates the session (destroys and reinitializes).
- `__destruct()`: Automatically saves session changes when the object is destroyed.

## Usage Example

```php
use SDF\Library\Session;

// Initialize the session
Session::init();

// Set a session value
Session::set('user_id', 123);

// Get a session value
$userId = Session::get('user_id');

// Check if a session key exists
if (Session::has('user_id')) {
    echo "User is logged in";
}

// Remove a session value
Session::remove('user_id');

// Destroy the session
Session::destroy();
```

## Features

- Provides a simple interface for managing PHP sessions.
- Uses a temporary array for modifications, allowing for bulk updates.
- Automatically saves changes when the Session object is destroyed.
- Supports session regeneration for security purposes.

## Notes

- This library assumes that PHP's session functions are available and properly configured in your environment.
- The `session_start()`, `session_status()`, and `session_destroy()` functions are used internally, which may require appropriate PHP settings.

This Session library offers a convenient way to manage session data in your SDF-based application, providing an abstraction layer over PHP's native session functions.
