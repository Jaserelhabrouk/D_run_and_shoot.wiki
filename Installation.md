### Mac and Linux
***
1. Download and install SDL2 library using the following links:

* [SDL2](https://www.libsdl.org/download-2.0.php)
* [SDL2-ttf](https://www.libsdl.org/projects/SDL_ttf/)
* [Installation](https://wiki.libsdl.org/Installation)

2. Lunch the Terminal and use the following commands to clone the game repository, compile and run the program.

```sh
$ git clone https://github.com/Jaserelhabrouk/D_run_and_shoot repo
$ cd repo
$ make
$ bin/main
```
3. To clean the repository
```sh
$ make clean
```
4. To create .html page for doxegen comments use the following commands.
```sh
$ doxygen
$ open doc/html/index.html
```
### Windows
***
For Windows, you need to set up SDL 2 on MinGW firstly. Please refer to following steps:

1. Download Development Libraries for SDL 2 from following websites:
* [SDL2](http://libsdl.org/release/SDL2-devel-2.0.12-mingw.tar.gz)
* [SDL2-ttf](http://www.libsdl.org/projects/SDL_ttf/release/SDL2_ttf-devel-2.0.15-mingw.tar.gz)

2. Unzip and copy all included content of sub folder as "x86_64-w64-mingw32" respectively to C:\mingw_dev_lib

3. Add path "C:\mingw_dev_lib\bin" to "Path" in System variables

4. Download Mingw64 
* [Mingw64](https://sourceforge.net/projects/mingw-w64/files/Toolchains%20targetting%20Win32/Personal%20Builds/mingw-builds/installer/mingw-w64-install.exe/download)

5. Install Mingw64 with the architecture option "x86_64" selected.

6. Add path "C:\Program Files\mingw-w64\x86_64-8.1.0-posix-seh-rt_v6-rev0\mingw64\bin" to "Path" in System variables.

7. Launch cmd window, direct to path of the project

8. execute command "mingw32-make"

9. run main.exe in the bin directory of the project to run the program.

```sh
$ git clone https://github.com/Jaserelhabrouk/D_run_and_shoot repo
$ cd repo
$ mingw32-make
$ bin/main.exe
```

***
