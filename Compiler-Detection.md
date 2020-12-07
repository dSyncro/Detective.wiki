# Compiler Detection

## Table of contents

* [Introduction](#introduction)
* [Runtime API](#runtime-api)
  * [getCompiler() function](#getcompiler-function)
  * [getCompilerVersion() function](#getcompilerversion-function)
  * [Compiler Enum](#compiler-enum)
* [Definitions](#definitions)
* [Notes](#notes)

## Introduction

Detective provides facilities to detect the compiler in use.
The compiler in use is deduced at compile-time but checking for a particular compiler can be done both at compile-time (macros) and runtime (Compiler enum).

## Runtime API

Runtime API is defined in `Detective` namespace.

### `getCompiler()` function

The function:

```cpp
Compiler Detective::getCompiler();
```

returns the compiler detected as specified in the [Compiler Enum](#compiler-enum).

### `getCompilerVersion()` function

The function:

```cpp
Compiler Detective::getCompilerVersion();
```

returns an unsigned long value representing the compiler version. It returns 0 if compiler version cannot be deduced.

### Compiler Enum

The compiler enum represents all the supported compilers.

#### Unknown 
> Compiler cannot be deduced.

#### AsmJS
> AsmJS compiler.

#### Borland
> Borland C++ compiler.

#### Cling
> Cling compiler.

#### Clang
> Clang compiler.

#### CLR
> Common Language Runtime.

#### Cray
> Cray compiler.

#### DigitalMars
> DMS compiler.

#### Emscripten
> Emscripten compiler.

#### Fortran
> Fortran compiler.

#### GCC
> GCC compiler.

#### IBM
> IBM compiler.

#### Intel
> Intel compiler.

#### MinGW
> MinGW compiler.

#### MSC
> Microsoft compiler.

#### Nvidia
> Nvcc compiler.

#### Portland
> Portland C++ compiler.

#### Sun
> Oracle/Sun compiler.

#### WebAssembly 
> Web Assembly compiler.

## Definitions

At compile-time, definitions in the form of macros are provided

### DETECTIVE_COMPILER
> Holds the compiler value from the [Compiler Enum](#compiler-enum).

### DETECTIVE_COMPILER_VERSION
> Holds the compiler version, holds 0 if it cannot be deduced.

### DETECTIVE_COMPILER_ASMJS
> Defined when compiling with `AsmJS`.

### DETECTIVE_COMPILER_BORLAND
> Defined when compiling with `Borland C++`.

### DETECTIVE_COMPILER_CLING
> Defined when compiling with `Cling`.

### DETECTIVE_COMPILER_CLR
> Defined when compiling with `Common Language Runtime`.

### DETECTIVE_COMPILER_CRAY
> Defined when compiling with `Cray`.

### DETECTIVE_COMPILER_DIGITALMARS
> Defined when compiling with `Digital Mars Compiler`.

### DETECTIVE_COMPILER_EMSCRIPTEN
> Defined when compiling with `Emscripten`.

### DETECTIVE_COMPILER_GCC
> Defined when compiling with `GCC`.

### DETECTIVE_COMPILER_FORTRAN
> Defined when compiling with `Fortran`.

### DETECTIVE_COMPILER_IBM
> Defined when compiling with `IBM C++`.

### DETECTIVE_COMPILER_INTEL
> Defined when compiling with `Intel Compiler`.

### DETECTIVE_COMPILER_MINGW
> Defined when compiling with `MinGW`.

### DETECTIVE_COMPILER_MSC
> Defined when compiling with `Microsoft Compiler`.

### DETECTIVE_COMPILER_SUN
> Defined when compiling with `Oracle/Sun Compiler`.

### DETECTIVE_COMPILER_NVIDIA
> Defined when compiling with `Nvcc`.

### DETECTIVE_COMPILER_PORTLAND
> Defined when compiling with `Portland C++`.

### DETECTIVE_COMPILER_WEBASSEMBLY
> Defined when compiling with `Web Assembly`.

### DETECTIVE_COMPILER_UNKNOWN
> Defined when compiler cannot be deduced.

## Notes
For common needs it is suggested to prefer runtime API instead of the macro based one.