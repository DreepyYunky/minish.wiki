Before we write down anything, we need to ask, what is a shell?

Well, a shell, simply, is a program that exposes the computer to the average user.

Let's use the most popular shell, bash. Bash stands for the **B**ourne **A**gain **SH**ell and was developed by Brian Fox for GNU. When you type a command, for example, `cd` (which changes directory) it interprets the command, and changes directory based on the values given to it. For example:

``sh
cd my-stuff
``
It interprets, takes the value passed (`my-stuff`) then goes to `~\my-stuff` (or any place like that)

If you've programmed, you might've probably already used a shell.

## But my shell isn't like bash

Ok, you might've seen already that my shell isn't like bash. Bash is a UNIX shell which uses things like the `pid` or functions like `wait()` or `sleep()`.

Instead my shell is platform independent(<abbr title="My default directory is for Windows, but I guess If you 'translate' for any other OS">*</abbr>) and this is how it will work:
1. It will prompt for user-input
2. Then once user input has been taken we'll split the command into two, the command value (which will store the command itself, and will allow us to run a command or throw an error for an unrecognized command) and the value (the command will act based on the value passed)
3. Then will run the command ("running" will be as simple as a function that contains what the command does)
4. Prompt again, allowing the user to write out another command

My shell is very much inspired by Command Prompt and PowerShell, who, by definition of a shell, count as shells.

Now that we know what a shell is, let's write the prompt!