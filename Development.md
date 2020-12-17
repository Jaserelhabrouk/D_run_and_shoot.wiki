## Developer Guide


***
For Windows, you need to set up SDL 2 on MinGW firstly. Please refer to following steps:

1. Download Development Libraries for SDL 2 from following websites
* http://libsdl.org/release/SDL2-devel-2.0.12-mingw.tar.gz
* http://www.libsdl.org/projects/SDL_image/release/SDL2_image-devel-2.0.5-mingw.tar.gz
* http://www.libsdl.org/projects/SDL_ttf/release/SDL2_ttf-devel-2.0.15-mingw.tar.gz

2. Unzip and copy all included content of sub folder as "x86_64-w64-mingw32" respectively to C:\mingw_dev_lib

3. Add path "C:\mingw_dev_lib\bin" to "Path" in System variables

4. Download Mingw64 
* https://sourceforge.net/projects/mingw-w64/files/Toolchains%20targetting%20Win32/Personal%20Builds/mingw-builds/installer/mingw-w64-install.exe/download

5. Install Mingw64 with the architecture option "x86_64" selected.

6. Add path "C:\Program Files\mingw-w64\x86_64-8.1.0-posix-seh-rt_v6-rev0\mingw64\bin" to "Path" in System variables.

7. Launch cmd window, direct to path of the project

8. execute command "mingw32-make"

9. run main.exe in the bin directory of the project to run the program.

***



## User Manual

HERE WE SHOULD TELL THE USER WHAT SHE OR HE NEEDS TO DOWNLOAD AND ALL THE STEPS REGARDING THAT.