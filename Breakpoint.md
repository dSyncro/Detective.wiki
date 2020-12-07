# Breakpoint

## Table of contents

* [Introduction](#introduction)
* [How To Use](#how-to-use)

## Introduction

Imagine launching breakpoints from your code. What would you need it for? This kind of breakpoint is platform, IDE and compiler independent. And you can launch it from code! Meaning you can control their flow from your codebase. A suitable use for this kind of breakpoint is assertion, but you can create other awesome things if you are creative enough.

## How To Use

```cpp 
DETECTIVE_BREAKPOINT()
``` 
Is the only thing you need to throw the breakpoint. It is defined as a function or a function-like macro depending on your setup.