# Bitmaps

Directly generating an image by printing out an uncompressed, unserialized bitmap.

* [mrozycki/bitmaps](https://github.com/mrozycki/bitmaps)
* [Bitmaps\! Or "Images and Animations Without Linking External Libraries" \- Mariusz Różycki C\+\+ on Sea \- YouTube](https://www.youtube.com/watch?v=2OZR9_appAA)
* [Walkthrough: Compiling a Native C\+\+ Program on the Command Line \| Microsoft Docs](https://docs.microsoft.com/en-us/cpp/build/walkthrough-compiling-a-native-cpp-program-on-the-command-line?view=msvc-170)

```
cl /EHsc hello.cpp
cl /W4 /EHsc file1.cpp file2.cpp file3.cpp /link /out:program1.exe
cl /EHsc mandelbrot.cpp
mandelbrot.exe > foo.pbm
```
* [ImageMagick – Convert, Edit, or Compose Digital Images](https://imagemagick.org/script/index.php)
```
magick foo.pbm foo.png
magick foo.pbm -compress none foo.ppm
```
