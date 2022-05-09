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

# Line Drawing

* https://github.com/miloyip/line "2D Line Drawing Samples" Bresenham, Anti-aliasing by super sampling, Anti-aliasing by SDF
* https://stackoverflow.com/questions/24679963/precise-subpixel-line-drawing-algorithm-rasterization-algorithm/24682318#24682318
* http://members.chello.at/~easyfilter/bresenham.html anti-aliased version, also circle and Bezier
* https://en.wikipedia.org/wiki/Line_drawing_algorithm
  * https://en.wikipedia.org/wiki/Bresenham%27s_line_algorithm
  * https://en.wikipedia.org/wiki/Digital_differential_analyzer_(graphics_algorithm)
  * https://en.wikipedia.org/wiki/Xiaolin_Wu%27s_line_algorithm

Windows specific
* https://docs.microsoft.com/en-us/windows/win32/gdiplus/-gdiplus-about-gdi--about GDI+
* https://docs.microsoft.com/en-us/windows/win32/gdiplus/-gdiplus-drawing-a-line-use
* https://docs.microsoft.com/en-us/windows/win32/gdiplus/-gdiplus-antialiasing-with-lines-and-curves-about
