# Customization Flags

## Table of contents

* [Introduction](#introduction)
* [How To Use](#how-to-use)
* [Definitions](#definitions)

## Introduction
Detective does not offer a lot of customization possibilities, but for sure it offers the ones you need.
Customizations are provided in the form of flags, that you have to define before library inclusion.
Flags may also be defined later, but it is not suggested, it can lead to undefined behaviour.
Check [Definitions](#definitions) section to see the list of all the possible flags.

## How To Use
The only requirement is to define each flag before including Detective. Thats it!

However, the best way to setup customization flags is probably to define them before in a *.cpp file before including Detective.
```cpp
#define <flag1>
#define <flag2>
...
#include "Detective.h"
```

## Definitions

### DETECTIVE_BYTE_TYPE
> Type to use as byte.

### DETECTIVE_SHORT_TYPE
> Type to use as short.

### DETECTIVE_INT_TYPE
> Type to use as int.

### DETECTIVE_LONG_TYPE
> Type to use as long.

### DETECTIVE_USHORT_TYPE
> Type to use as unsigned short.

### DETECTIVE_UINT_TYPE
> Type to use as unsigned int.

### DETECTIVE_ULONG_TYPE
> Type to use as unsigned long.

### DETECTIVE_FLOAT_TYPE
> Type to use as float.

### DETECTIVE_DOUBLE_TYPE
> Type to use as double.

### DETECTIVE_POINTER_TYPE
> Type to use as generic pointer.

### DETECTIVE_POINTER_TYPE
> Type to use as generic pointer.

### DETECTIVE_ASSURES_CPP_STANDARD
> An integer representing the C++ standard assured by the user.

### DETECTIVE_TARGET_OS
> Represents the OS you are trying to compile to. By default it expands to DETECTIVE_OS. (Must be part of the [OS Enum](https://github.com/dSyncro/Detective/wiki/OS-Detection/#os-enum)).