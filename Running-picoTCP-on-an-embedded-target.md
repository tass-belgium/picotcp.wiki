
Each  module,  option  and  feature  included  in  the  code  base  must  be  explicitly  enabled  by
defining a specific `PICO_SUPPORT`
preprocessor variable.  If the default Makefile is used to
compile PicoTCP, this can be done using command line options when running make. The syntax
required to compile the protocol in a library (the default Makefile target) is the following:
make [MAKEARG=VALUE]