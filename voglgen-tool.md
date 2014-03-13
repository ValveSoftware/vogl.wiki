voglgen reads the various GL/GLX spec and .txt files under the "glspec" directory and creates numerous of C .inc files which are used to auto-generate the interceptor's GL/GLX entrypoints and fill in function/parameter/type/etc. tables.

There are two scripts under the bin directory that will run voglgen for you (make sure your current directory is "glspec"):

```code
bin/voglgen_run.sh
bin/voglgen_copy.sh
```

voglgen_run.sh writes all the generated .inc files into the bin directory. To use these newly generated files in future builds, run voglgen_copy.sh.

Run "voglgen --debug" to get a summary of all the GL/GLX entrypoints we currently support.

We'll add more info soon on how to add new GL/GLX or custom functions to the whitelist, etc.

