## How to generate a Mac DMG

- Compile VChar64 in RELEASE mode
- run `macdeployqt vchar64.app -dmg`

Example:
```
$ ~/Qt/5.5/clang_64/bin/macdeployqt build-vchar64-Desktop_Qt_5_5_0_clang_64bit-Release/vchar64.app -dmg`
```

## How to generate a Windows Zip file

- Compile VChar64 in RELEASE mode using MinGW 32-bit
- run `windeployqt release/vchar64.exe --no-translations --no-quick-import`
- copy `~/Qt/5.5/mingw492_32/bin/libgcc_s_dw2-1.dll`, `~/Qt/5.5/mingw492_32/bin/libstdc++-6.dll`, `~/Qt/5.5/mingw492_32/bin/libwinpthread-1.dll`

Example:
```
$ windeployqt.exe release/vchar64.exe --no-translations --no-quick-import
$ cd release/
$ rm -rf *.cpp
$ rm -rf *.o
$ cp /c/Qt/5.5/mingw492_32/bin/libgcc_s_dw2-1.dll .
$ cp /c/Qt/5.5/mingw492_32/bin/libwinpthread-1.dll .
$ cp /c/Qt/5.5/mingw492_32/bin/libstdc++-6.dll .
$ cd ..
$ mv release vchar64-0.0.7
$ zip -r vchar64-0.0.7.zip vchar64-0.0.7
```
