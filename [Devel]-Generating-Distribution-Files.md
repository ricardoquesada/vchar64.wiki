## How generate a release build

```
$ mkdir build
$ cd build
$ qmake ..
$ make -j8
```

## How to generate a Mac DMG

After generating a release build do:

- run `macdeployqt vchar64.app -dmg -codesign=identity`

Example:
```
$ cd bin/
$ macdeployqt VChar64.app -dmg -codesign="Mac Developer: Ricardo Quesada"
```

The generated .dmg won't have the examples, but will have the Qt libraries, so in order to have the examples you need to:
```
$ rm *.dmg
$ cp -R ../../examples .
$ cd ..
$ mv bin vchar64-0.0.8
```

And then generate the DMG of the vchar64-0.0.8 folder manually using [Disk Utility](http://stackoverflow.com/questions/367751/creating-a-dmg)


## How to generate a Windows Zip file

After generating a release build do:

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