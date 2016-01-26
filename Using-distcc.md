Tomatoware's native development environment simplifies creating binaries for arm & mipsel routers.

### Pros
Running `./configure --prefix=/mmc` on the router is a lot easier than cross-compiling, especially when the application you want to compile has other dependencies.  Additionally, many application may requires patches to be cross-compiled, or may not support being cross-compiled at all. Native compilation removes **many** obstacles when compared to cross-compilation. Overall the process itself is less stressful and much easier when it can be done in a native environment.

### Cons
The biggest drawback of native compilation however, is that you are limited to the speed of the router.  ARM routers have made this process a lot more bearable since they are **so** much faster.  Most ARM routers are multi-core, so you can _almost_ double the compilation speed running `make -j2`.