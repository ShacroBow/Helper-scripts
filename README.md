# Helper-scripts
A bunch of helper scripts i made to help me use linooox better.

## setup

Drop them in `~/bin/` and make sure that's on your PATH:

this is so it will be executable everywhere like any other binary.
like `ls` or `cat`. etc..


if you want to set a custom path. you can add it to your ./bashrc or ./zshrc file

like this
```bash
echo 'export PATH="$HOME/bin:$PATH"' >> ./*rc # with * being your shell. dont execute this current line as it will put export path in literally all your rc files. .vimrc .inputrc .*rc
```
this is how it would look if you use bash.
```bash
echo 'export PATH="$HOME/bin:$PATH"' >> ./bashrc
```
but if you put it in the /$HOME/bin == ~/bin you will have it everwhere.

## mkpp
my cpp file generator. i know make file can do what this does. but its bash.

Compiles with `c++ -Wall -Werror -Wextra -std=c++98`.

### Use

boilerplate:
```bash
mkpp -t foo          # writes foo.cpp (minimal main, commented include)
mkpp -c              # writes main.cpp (same as -t, default name is main)
mkpp -h foo          # writes Foo.hpp (orthodox canonical class)
mkpp -t foo -h foo   # writes both, and uncomments the include in foo.cpp
mkpp -t foo -h bar   # writes foo.cpp and Bar.hpp. foo.cpp has commented "Foo.hpp" chnage manually
mkpp                 # writes usage
mkpp bar.cpp         # if bar.cpp doesnt exist it will show usage. And exit.

```

compile:
```bash
mkpp bonzo.cpp       # compiles bonzo.cpp -> bonzo
mkpp bonzo           # compiles bonzo.cpp -> bonzo the same way
```

notes:
- if a binary with the same name already exists, it gets overwritten.
- if you run it without flags and the file doesn't exist, it prints usage.
- its good i promise. 👍

## mksh

Creates an empty executable shell script with a `#!/usr/bin/env bash` shebang.

```bash
mksh deploy-stuff     # writes "deploy-stuff", chmod +x
```

Won't touch a file that already exists. Takes exactly one argument — no flags, no extras.
