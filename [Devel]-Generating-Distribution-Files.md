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

- run `windeployqt release/vchar64.exe --no-quick-import`
- copy `~/Qt/5.5/mingw492_32/bin/libgcc_s_dw2-1.dll`, `~/Qt/5.5/mingw492_32/bin/libstdc++-6.dll`, `~/Qt/5.5/mingw492_32/bin/libwinpthread-1.dll`

Example:
```
$ mkdir vchar64-0.0.8
$ cd vchar64-0.0.8
$ mv ../vchar64.exe .
$ mv ../translations . 
$ windeployqt.exe vchar64.exe --no-quick-import
$ cp /c/Qt/5.5/mingw492_32/bin/libgcc_s_dw2-1.dll .
$ cp /c/Qt/5.5/mingw492_32/bin/libwinpthread-1.dll .
$ cp /c/Qt/5.5/mingw492_32/bin/libstdc++-6.dll .
$ cd ..
$ zip -r vchar64-0.0.8.zip vchar64-0.0.8
```

Optional: Use `--no-translations` in `windeployqt` to avoid adding translation files