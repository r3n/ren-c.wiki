# Adding VIEW

~~ For latest design and status go visit: https://github.com/r3n/Designs/wiki/ ~~

For starters limiting this to Linux for now.

In the REN-C sources there is a folder with code for VIEW. It is also contained in the default build config. The code says that the code here is being taken out. It should be!

This should only be compiled for the case that VIEW is needed in REN-C. For example for use on a webserver only core functionality will be needed.

View could be done in multiple ways, there are a few libraries around.

This moments choice is GTK(3).

First goal will be adding the functionality to display a window on the screen and being able to close this when a function VIEW is called. (Does this make sense?)

Then we will add ways to choose the Graphics library used, perhaps even dynamically so depending on which system is installed the program can be switched to use the installed one(s). (Just another crazy idea)

