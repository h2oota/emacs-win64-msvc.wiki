# GNU Emacs for 64-bit windows
## branches
* master: branch for tracking git://git.sv.gnu.org/emacs.git
* win64-msvc: Modification for VisualStudio 2015
* win64-ime: Add IME control capability

## Prepare build environments
* Requirements  
msys2 and VisualStudio2015

### Setup MSYS2 build environment  
In this section, you need administrator privileges.  

* Install the MSYS2 base system
You can download the x86_64 version of MSYS2 (i.e. msys2-x86_64-<date>.exe)
from
 https://sourceforge.net/projects/msys2/files/Base/x86_64  
Run this file to install MSYS2 base system.

* Update the MSYS2 base system
Open mingw64_shell.bat in your MSYS2 directory and you will see a BASH window opened.  
Run update-core. If your MSYS2 don't have yet update-core script you should read
 https://sourceforge.net/p/msys2/wiki/MSYS2%20installation/#iii-updating-packages  
You should close the BASH window after updating it.

* Install base-devel package  
pacman -S base-devel

## Build
* Checkout win64-msvc or win64-ime.
* Open mingw64_shell.bat from **VS2015 x64 Tools Command Prompt**. 
* Run autogen  
 ./autogen.sh
* Apply patch to the compile script  
 git --git-dir= apply -p1 build-aux__compile.patch
* Run configure  
  CC="$(cygpath -m $PWD)/build-aux/compile cl" AR="$(cygpath -m $PWD)/build-aux/compile ar" WINDRES="$(cygpath -m $PWD)/build-aux/compile rc -nologo" LDFLAGS="-Wl,-debug" CFLAGS="-nologo -MD -WX" CPPFLAGS="-DWINVER=0x0502 -D_WIN32_WINNT=0x0502 -Drestrict= " WARN_CFLAGS="-we4013 -we4311 -we4312 -we4313 -we4133 -we4242 -we4293 -wd4034" WERROR_CFLAGS="-WX" LIBS_SYSTEM="-ladvapi32 -luser32 -lshell32" ./configure --prefix="$(cygpath -m "$PROGRAMFILES")/GNU/Emacs$(sed -e '/AC_INIT/!d' -e 's/.*GNU Emacs[, ]*\([0-9]*\)\..*/\1/' configure.ac)" --host=x86_64-w64-mingw64 --target=x86_64-w64-mingw64 --build=x86_64-w64-mingw64 --with-jpeg --with-xpm --with-png --with-tiff --with-rsvg --with-xml2 --with-gnutls --without-imagemagick --with-zlib=zdll
* Make  
  make all

## Install
* install to temporary directory  
  make install prefix="$(cygpath -m $PWD)/root"
* copy Emacs to Program Files  
  open command prompt with administrator privileges.  
  robocopy root "c:\Program Files\GNU\Emacs25"  /s /copy:dat