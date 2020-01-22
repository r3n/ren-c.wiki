# How to envision building VIEW for REN/C?

Core is made up of various modules or parts that together form the Core program.

![Core](https://github.com/r3n/rencbuild/blob/master/images/ren-c-core.png)

When VIEW is to be compiled we get an extra module or part

![](![Core](https://github.com/r3n/rencbuild/blob/master/images/ren-c-view.png))

The VIEW module can contain the code for directly dealing with for example GTK or it is just capable of calling a library that does the hard work.

In the end we want the compilation process to be simple as well as the user experience.
