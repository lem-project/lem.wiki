## lem-pdcurses

![pdcurses](https://github.com/cxxxr/lem/blob/master/screenshots/pdcurses.png)

1. Installation
   1. Setup MSYS2  
      https://www.msys2.org/
   2. Install MinGW-w64 toolchain  
      Open 'MSYS2 MSYS Shell' from program menu and run the following commands.
      ```
      pacman -S base-devel
      pacman -S mingw-w64-x86_64-toolchain
      ```
   3. Install PDCurses  
      Open 'MSYS2 MinGW 64-bit Shell' from program menu and run the following commands.
      ```
      pacman -S mingw64/mingw-w64-x86_64-pdcurses
      cp -i /mingw64/include/pdcurses.h /mingw64/include/ncurses.h
      ```
   4. Install Roswell  
      https://github.com/roswell/roswell/wiki/Installation#windows  
      Add the extracted directory path to the environment variable PATH.
   5. Setup Roswell
      ```
      ros setup
      ```
   6. Install Lem
      ```
      ros install cxxxr/lem
      ```
   7. Install Utility
      ```
      ros install cxxxr/async-process
      ```

2. Usage
   - Open 'MSYS2 MinGW 64-bit Shell' from program menu and run the following command.  
     ```
     winpty ros -Q -s lem-pdcurses -L sbcl-bin -- $USERPROFILE/.roswell/bin/lem-ncurses
     ```
     The screen of Lem editor will be displayed and you can use it like emacs without any settings.  
     (You can also set the alias as follows in such as .bashrc
     ```
     alias lem='winpty ros -Q -s lem-pdcurses -L sbcl-bin -- $USERPROFILE/.roswell/bin/lem-ncurses'
     ```
     Then, you can run Lem by only 'lem' command.)

3. Update
   - Update Lem
     ```
     ros update lem
     ```

4. Other information
   - (Japanese)
     - https://gist.github.com/Hamayama/deba598ab70f5d5d6952b51f82793473
     - https://gist.github.com/Hamayama/12d5e637fc684e1d7e58e96aad5d0728


## lem-capi
- LispWorks licence is required.


## lem-opengl
- https://github.com/pupcraft/lem-opengl

![](https://camo.githubusercontent.com/217962b08494e229ef9f04555f83eec3cff4f89f/68747470733a2f2f696d672e796f75747562652e636f6d2f76692f4a675541444937617843382f302e6a7067)


(2019-6-5)
