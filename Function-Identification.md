# Function Identification

## Table of contents

* [Introduction](#introductions)
* [Definitions](#definitions)
* [Notes](#notes)

## Introduction

Detective helps you get function names and/or signatures.
These values are returned by the respective macro in the form of a C-style string (`const char*`).

## Definitions

### DETECTIVE_FUNCTION_NAME
> Returns the name of the function or method in which it is contained.

### DETECTIVE_FUNCTION_SIGNATURE
> Returns the signature of the function or method in which it is contained.

## Notes
* The reason why these macros are not wrapped into a sweet function or method is the same why you must not do it youself:
wrapping these macros into a function makes them return the wrapper function name/signature, instead of the caller one.
* Function signature format is compiler dependant, do not rely on it.