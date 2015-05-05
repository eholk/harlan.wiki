

## Core Library

These libraries are included in every Harlan program, providing what is considered essential in any program.

### Syntax

### Functions

***

`open_outfile :: (str) -> (ptr ofstream)`

*Arguments:*
 * `name :: str` - The name of the file to open.

*Return Value:* A file pointer that can be used with `close_outfile` and as a target for `print` and `println`.

***

`close_outfile :: ((ptr ofstream)) -> void`

*Arguments:*
 * `file :: (ptr ofstream)` - A file to close. This should have been returned by `open_outfile`.

*Return Value:* None.

## IO

The IO library provides support for reading and writing files.

Usage:
```
(import io)
```

### Functions

***
`file-open :: (str) -> (ptr file)`

Opens a file for reading.

*Arguments:*
 * `filename :: str` - The name of the file to open.

*Return Value:* A pointer to a file object that can be used for
 further IO functions.

## Graphics

## Foreign Function Interface
