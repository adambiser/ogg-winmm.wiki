# Setting Up for Windows Development
1. Go to https://osdn.net/projects/mingw/releases/ and download "mingw-get-setup.exe".
2. Run "mingw-get-setup.exe" and install:
    + mingw-developer-toolkit-bin
    + mingw32-base-bin
    + mingw32-gcc-g++-bin
    + msys-base-bin
3. Go to the "bin" folder of your MinGW installation (ie: C:\MinGW\bin)
4. Copy "windres.exe" to "mingw32-windres.exe"
5. Open the "ogg-winmm" source folder and create a "libs" subfolder.
6. Open the "libs" subfolder and create an "include" subfolder.
7. Go to https://www.xiph.org/downloads/ and download:
    + libogg-1.3.3.zip
    + libvorbis-1.3.6.zip
8. Open libogg-1.3.3.zip and extract the "libogg-1.3.3/include/ogg" folder in the ZIP to "ogg-win\libs\include".
9. Open libvorbis-1.3.6.zip and extract the "libvorbis-1.3.6/include/vorbis" folder in the ZIP to "ogg-win\libs\include".

# Compiling in Windows
Once MinGW is set up (see above), open a command prompt to your ogg-winmm source folder and run:
> SET PATH=%PATH%;C:\MinGW\bin;C:\MinGW\msys\1.0\bin  
> mingw32-make
