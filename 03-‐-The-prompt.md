Ok, now that we know about what a shell is, let's get started writing our shell! Minish works by prompting the user to write a command, running the command, then prompting the user again.

So, let's write the prompt!

## Prerequisites

We do need somethings first before we start writing.

First we need some compiler that compiles C++. I won't be writing any object-oriented code, but I'll be using C++ headers like `<iostream>` and `<fstream>`. GCC (`g++`) or Clang (`clang++`) or even MSVC (`cl`) is ok.

We also need a text editor or source code editor. Just an editor that can save our code.

That's all!

## Our Prompt

First let's import all the files we'll be using:

```c++
#include <cstddef>
#include <iostream>
#include <fstream>
#include <string>
#include <filesystem>
```
Ok, with all those files imported, let's define this macro that'll act as our default directory, now I'm a Windows user, so this value is for Windows, but you can "translate" code for any other OS.
```c++
#define DEFAULT_DIR "C:/Users/USER"
```