

## Windows: Using Alternate Toolchains

Visual Studio can compile for various CPUs using various toolchains. For example VS2017 can compile for the old Windows Vista using the "XP" toolchain. Or it can compile using the "v140" toolchain which makes binaries compatible with the VS2015 compiler. You may need to define the compiler toolset with the cmake -T option if your project needs a non-default compiler toolset.

For example:

```
cmake -G "Visual Studio 15 2017 Win64" -T v140 ..
```
