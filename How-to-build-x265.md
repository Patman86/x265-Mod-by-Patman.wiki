Hello everyone,

Here I will give you short instructions on how you could use my scripts to create a regular x265 or my x265 mod. It is important that you have a main directory, for example x265. In this main directory there are two folders called x265 and x265M, where x265 is the clone of the regular build and x265M is the clone of my mod. Then copy the files attached here to the main directory.

I create the builds with msys2 (MinGW) and MSVC (Visual Studio).

The following switches are available for the scripts:

**msys2 (MinGW)**

* "$1" = "32" - 32-bit version
* "$1" = "64" - 64-bit version
* "$2" = "O" - regular build
* "$2" = "M" - Mod Build
* "$3" = "" - generic
* "$3" = "has" - haswell
* "$3" = "sky" - skylake
* "$3" = "sandy" - sandybridge
* "$3" = "alder" - alderlake
* "$3" = "ver2" - znver2
* "$3" = "ver3" - znver3
* "$3" = "ver4" - znver4

Example

Build_Script_x265.sh 64 M ver2 - created a 64bit version of my mod with znver2 optimizations

**MSVC (Visual Studio)**

* %1 = "32" - 32-bit version
* %1 = "64" - 64-bit version
* %1 = "O" - regular build
* %1 = "M" - Mod Build
* %1 = "AVX" - AVX optimized
* %1 = "AVX2" - AVX2 optimized
* %1 = "AVX512" - AVX512 optimized

Example

Build_Script_x265.bat 64 O AVX - created a 64bit version of the regular build with AVX optimizations

The scripts called Auto_ generate all versions of the 64bit build of my mod, but needed the Build_Script.

Scripts

***

* [msys2 Auto_Build_Script](https://www.mediafire.com/file/63a5akmadherfu0/Auto_Build_Script_x265.sh/file)
* [msys2 Build_Script](https://www.mediafire.com/file/0yad38jc0yhi0jv/Build_Script_x265.sh/file)

* [MSVC Auto_Build_Script](https://www.mediafire.com/file/w7k3cjiy151nboq/Auto_Build_Script_x265.bat/file)
* [MSVC Build_Script](https://www.mediafire.com/file/j33lfgezvmlkdm4/Build_Script_x265.bat/file)