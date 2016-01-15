### This guide is in a transition state: it will morph into a shell script soon™ 

- Install [msys2](https://msys2.github.io/) on `C:\msys32`. When the wizard asks, don't open the shell. 

From now on, you need to use `mingw32_shell.bat` from `C:\msys32`. Open up a shell and go:

- update base packages:
```
pacman -Syu --noconfirm
```

- probably it will break because of runtime updates, so exit the shell and open it up again before continuing

- install openage deps
```
pacman -S --needed --noconfirm git make cmake mingw-w64-i686-{\
  gcc,pkg-config,make,cmake,openssl,libogg,opusfile,opus-tools,\
  SDL2,SDL2_image,libepoxy,freetype,ftgl,doxygen,dlfcn,\
  python3{,-{pip,numpy,Pillow,pygments}}}
```

- install cython via pip3:
```
pip3 install cython
```

- clone openage:
```
git clone https://github.com/SFTtech/openage
cd openage
```

- cmake magic:
```
mkdir build && cd build
cmake -G "MSYS Makefiles" .. 
```

- just build it already! (note: this still breaks, needs moar patching)
```
make
```

- Move AoE2 directory to `C:/msys2/home/<user>/aoe2` and convert assets: **outdated**
```
PYTHONPATH=py python3 -m openage.convert -v media -o "assets/converted" "/c/Program Files (x86)/Age of Empires/" graphics:*.* terrain:*.* sounds0:*.* sounds1:*.* gamedata0:*.* gamedata1:*.* gamedata2:*.* interface:*.*
```

- Convert all *.docx files from CRLF to LF:  **outdated, not sure if still needed**
```
find ./assets/converted/ | grep 'docx$' | xargs -n1 sed -rie 's/\r\n/\n/'
```

- you might need to install dejavu serif from [here](http://sourceforge.net/projects/dejavu/files/dejavu/2.34/dejavu-fonts-ttf-2.34.zip), just drop it in `C:\Windows\Fonts`

- enjoy openage on MSYS2! :dancer: ```
~/openage/build/cpp/openage
```