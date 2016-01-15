# THIS MAY OR MAY NOT WORK (guide is outdated)

Tested on a Windows7 32bit VM.

- Install [msys2](https://msys2.github.io/) on C:\msys2. When the wizard asks, don't open the shell. 

From now on, you need to use mingw32_shell.bat from C:\msys2. Open up a shell and go:
- `pacman -Syu`
- exit the shell and open it up again
- `pacman -S --needed --noconfirm git mingw-w64-i686-{gcc,pkg-config,make,cmake,openssl,libogg,opusfile,opus-tools,SDL2,SDL2_image,glew,freetype,ftgl,python3{,-{numpy,Pillow}}}`
- clone openage:
```
cd ~
git clone https://github.com/SFTtech/openage
cd openage
```
- cmake magic!:
```
mkdir build && cd build
cmake -G "MSYS Makefiles" ..
make
cd ..
```
- you might need to install dejavu serif from http://sourceforge.net/projects/dejavu/files/dejavu/2.34/dejavu-fonts-ttf-2.34.zip

- Move AoE2 directory to `C:/msys2/home/<user>/aoe2` and convert assets: **outdated**
```
PYTHONPATH=py python3 -m openage.convert -v media -o "assets/converted" "/c/Program Files (x86)/Age of Empires/" graphics:*.* terrain:*.* sounds0:*.* sounds1:*.* gamedata0:*.* gamedata1:*.* gamedata2:*.* interface:*.*
```
- Convert all *.docx files from CRLF to LF:  **outdated, not sure if still needed**
```
find ./assets/converted/ | grep 'docx$' | xargs -n1 sed -rie 's/\r\n/\n/'
```
- enjoy openage on MSYS2! :dancer: 

```
./build/cpp/openage
```