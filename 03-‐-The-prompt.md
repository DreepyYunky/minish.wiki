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

This Macro we just defined will be our starting directory.

Now we'll define variables we'll use:

```c++
string cmd;

string current_dir = DEFAULT_DIR;

string cmd_val;

string val;
```

Let's explain these:
`cmd` is the command itself. It can be any typical command like `cd <dir>`.

`current_dir` is the current working directory. It'll be used by commands in this shell

`cmd_val` is the value of the command. For example: `cd`.

`val` would be the value passed to a command. In an example like `cd` it'll be an existing directory.

Then the functions:
```c++
void start();

void get_command(string cmd);

void help();

void cd();

void file();

void cat();

void exit();
```

Ok, now that has been defined, we'll get to the main function:
```c++
int main (int argc, char *argv[]) {
	cout << "MINISH V1\n";
	while (true)
	{
		start();
		cin.ignore();
	}

	return 0;
}
```

Here, we print our shell's current version, and run the start function. We then run `cin.ignore()`. We do this to clear any additional characters like newlines.

`start()` is the prompt of our shell. I called it start because it starts the program, so you can rename it.
Start:
```c++
void start()
{
	// This is the start.
	cout << current_dir << "> ";
	cout.flush();
	getline(cin, cmd);
	get_command(cmd);
}
```

The first line we print the current directory. In most shells like `bash` and (if you'll consider it a shell) `cmd.exe`. This style is based off Command Prompt.

we flush because