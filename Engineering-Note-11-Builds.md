Builds are the Cinderellas of the software world. We all have to use them but they're not very interesting.

At its simplest a build is a process that takes an input and produces an output.
The input to a build is called the source and the output is often called the binaries
though this is not always the case.
The binaries are often executable files.

```c
#include <stdio.h>

int main()
{
  printf("Hello World\n");
  getchar();
  return 0;
}
```

To build:

```bash
$ gcc hello.c
```

## MSBuild

### Running msbuild

* /verbosity (/v)
 * q - quiet
 * m - minimal
 * n - normal
 * d - detailed
 * diag - diagnostic