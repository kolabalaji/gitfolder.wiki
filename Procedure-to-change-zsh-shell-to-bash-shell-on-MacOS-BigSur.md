# Procedure to Change zsh shell to bsh shell on Mac OS

## Steps:

### 1. Get the default shell in big sur mac Os.

Command : $echo $SHELL # To get the existing SHELL details

e.g:
$ echo $SHELL
/bin/zsh

### 2. Command to get the list of available SHELLS
e.g:
$ cat /etc/shells
List of acceptable shells for chpass(1).
Ftpd will not allow users to connect who are not using
one of these shells.

/bin/bash
/bin/csh
/bin/dash
/bin/ksh
/bin/sh
/bin/tcsh
/bin/zsh

### 3. Command to change zsh to bash shell

chsh -s /bin/bash

e.g:
$ chsh -s /bin/bash
Changing shell for mac.
Password for mac: 

### 4. Verify the shell. Changes will not reflect until we close all the terminal windows

$ echo $SHELL
/bin/zsh

### 5. Close the terminal window to reflect changes.

$ echo $SHELL
/bin/bash


### 6. If we want to change to default zshell follow same Procedure

The default interactive shell is now zsh.
To update your account to use zsh, please run `chsh -s /bin/zsh`.
For more details, please visit https://support.apple.com/kb/HT208050.