### Section still under development

## Use your compiler from our Makefile
As explained in (Build-process-explained) it is possible to use your compiler from our Makefile,
as long as it is mostly compatible with the GNU tools' syntax.
E.g. clang works just fine.
However, if this is not an option, you can easily create your own picoTCP build.
But you need to pay attention a few important details. See the next paragraph.

## Create your custom build process
If you can't, or don't want to use picoTCP's original Makefile, you can easily integrate it into you current build system or IDE. There are a few details to pay attention to:
* pico_defines.h
* which files to include
* ...