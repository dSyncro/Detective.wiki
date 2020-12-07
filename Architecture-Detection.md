# Compiler Detection

## Table of contents

* [Introduction](#introduction)
* [Runtime API](#runtime-api)
  * [getArchitecture() function](#getarchitecture-function)
  * [Architecture Enum](#architecture-enum)
* [Definitions](#definitions)
* [Notes](#notes)

## Introduction

Detective may find the architecture you are running on. see [Architecture Enum](#architecture-enum) to check for supported architectures.

## Runtime API

Runtime API is defined in `Detective` namespace.

### `getArchitecture()` function

The function:

```cpp
Architecture Detective::getArchitecture();
```

returns the architecture detected as specified in the [Architecture Enum](#architecture-enum).

### Architecture Enum

The architecture enum contains all the supported architectures.

#### Unknown 
> Architecture cannot be deduced.

#### X86
> x86 architecture.

#### X86_64
> x86_64 architecture.

#### ARM
> arm architecture.

#### ARM64
> arm64 architecture.

## Definitions

At compile-time, definitions in the form of macros are provided

### DETECTIVE_ARCHITECTURE
> Describes architecture in use as specified in the [Architecture Enum](#architecture-enum).

### DETECTIVE_ARCHITECTURE_X86
> Defined when using x86 architecture.

### DETECTIVE_ARCHITECTURE_X86_64
> Defined when using x86_64 architecture.

### DETECTIVE_ARCHITECTURE_ARM
> Defined when using arm architecture.

### DETECTIVE_ARCHITECTURE_ARM64
> Defined when using arm64 architecture.

### DETECTIVE_ARCHITECTURE_UNKNOWN
> Defined when architecture cannot be deduced.

## Notes
For common needs it is suggested to prefer runtime API instead of the macro based one.