# OS Detection

## Table of contents

## Introduction
Detective can also detect the OS you are running on. OS is deduced at compile-time. 
Anyway the [Runtime API](#runtime-api) should be preferred to the macro based one ([Definitions](#definitions) section).

## Runtime API

### `getOS()` function

The function

```cpp
bool Detective::getOS();
```

returns the OS detected as specified in the [OS Enum](#os-enum).

### `getTargetOS()` function

The function

```cpp
bool Detective::getTargetOS();
```

returns the target OS as specified in the [OS Enum](#os-enum).
By default it returns the same result of [getOS()](#getos-function) but this behaviour
may be changed customizing the [DETECTIVE_TARGET_OS]() definition.

### `is32Bit()` function

The function

```cpp
bool Detective::is32Bit();
```

Checks if you are running on a 32Bit device.

### `is64Bit()` function

The function

```cpp
bool Detective::is32Bit();
```

Checks if you are running on a 64Bit device.

### OS Enum
The OS Enum represents all the supported OS.

### Unknown
> OS cannot be deduced.

### Android
> Android OS.

### Apple
> Generic Apple OS.

### BSD
> BSD OS.

### FreeBSD
> FreeBSD OS.

### IOS
> Apple iOS.

### IPhoneSimulator
> Apple iPhone Simulator.

## Definitions

At compile-time, definitions in the form of macros are provided.

### DETECTIVE_OS
> Expands to the OS detected.

### DETECTIVE_TARGET_OS
> (Customizable definition)[], represents the OS you are trying to compile to. By default it expands to DETECTIVE_OS.

### DETECTIVE_OS_WINDOWS
> Defined when running on Windows.

### DETECTIVE_OS_APPLE
> Defined when running on an Apple device.

### DETECTIVE_OS_IPHONE_SIMULATOR
> Defined when running on an iphone simulator.

### DETECTIVE_OS_IOS
> Defined when running on an iOS device.

### DETECTIVE_OS_MAC
> Defined when running on MacOS.

### DETECTIVE_OS_ANDROID
> Defined when running on Android.

### DETECTIVE_OS_LINUX
> Defined when running on a Linux distribution.

### DETECTIVE_OS_WINDOWSCE
> Defined when running on a WindowsCE device.

### DETECTIVE_OS_WINDOWS
> Defined when running on Windows.

### DETECTIVE_OS_MSDOS
> Defined when running on MSDOS.

### DETECTIVE_OS_OS2
> Defined when running on OS2.

### DETECTIVE_OS_FREEBSD
> Defined when running on FreeBSD.

### DETECTIVE_OS_NETBSD
> Defined when running on NetBSD.

### DETECTIVE_OS_BSD
> Defined when running on BSD.

### DETECTIVE_OS_QNX
> Defined when running on QNX.

### DETECTIVE_OS_VXWORKS
> Defined when running on VxWorks.

### DETECTIVE_OS_MINIX
> Defined when running on Minix.

### DETECTIVE_OS_UNIX
> Defined when running on Unix.

### DETECTIVE_OS_UNKNOWN
> Defined OS cannot be deduced.