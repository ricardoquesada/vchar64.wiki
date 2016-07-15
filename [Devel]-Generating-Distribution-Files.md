
## Update translations

```
$ cd vchar64
$ lupdate src -ts translations/vchar64_es.ts
$ open translations/vchar64_es.ts
```
The commit and push the changes

## Tag it
```
$ cd vchar64
$ git tag -a 0.0.9
$ git push --tags
```

## How generate a release build

```
$ mkdir build
$ cd build
$ qmake ..
$ make -j8
```


## How to generate a Mac DMG

After generating a release build do:

- run `macdeployqt vchar64.app -codesign=identity -appstore-compliant`

Example:
```
$ cd bin/
$ macdeployqt VChar64.app -codesign="Mac Developer: Ricardo Quesada" -appstore-compliant
```

Alternatively, you can run `codesign` manually (in case macdeployqt crashes... which happens):
Example:
```
$ cd bin/
$ macdeployqt VChar64.app -appstore-compliant
$ codesign -s "Mac Developer: Ricardo Quesada" -v --deep VChar64.app
```

Now generate a .dmg including the missing examples
```
$ cp -R ../../examples .
$ cd ..
$ mv bin vchar64-0.0.8
```

And then generate the DMG of the vchar64-0.0.8 folder manually using [Disk Utility](http://stackoverflow.com/questions/367751/creating-a-dmg)

Optional: Use `-dmg` in `macdeployqt` to autogenerate the .dmg, but it won't have the examples

## How to generate a Windows Zip file

After generating a release build do:

- run `windeployqt vchar64.exe --no-quick-import`
- copy `~/Qt/5.5/mingw492_32/bin/libgcc_s_dw2-1.dll`, `~/Qt/5.5/mingw492_32/bin/libstdc++-6.dll`, `~/Qt/5.5/mingw492_32/bin/libwinpthread-1.dll`

Example:
```
$ mkdir vchar64-0.0.8
$ cd vchar64-0.0.8
$ mv ../vchar64.exe .
$ mv ../translations . 
$ windeployqt.exe vchar64.exe --no-quick-import
$ cp -R ../../examples .
$ cp /c/Qt/5.7/mingw530_32/bin/libgcc_s_dw2-1.dll .
$ cp /c/Qt/5.7/mingw530_32/bin/libwinpthread-1.dll .
$ cp /c/Qt/5.7/mingw530_32/bin/libstdc++-6.dll .
$ cd ..
$ zip -r vchar64-0.0.8.zip vchar64-0.0.8
```

Optional: Use `--no-translations` in `windeployqt` to avoid adding translation files