# Wiki Home

## Bitmaps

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

## Building and running Windows with VS Code
* [Configure VS Code for Microsoft C++](https://code.visualstudio.com/docs/cpp/config-msvc)
  * [The term 'cl.exe' is not recognized](https://code.visualstudio.com/docs/cpp/config-msvc#_the-term-clexe-is-not-recognized) 
  * [Run VS Code outside the Developer Command Prompt](https://code.visualstudio.com/docs/cpp/config-msvc#_run-vs-code-outside-the-developer-command-prompt)
* https://www.geeksforgeeks.org/vs-code-build-run-and-debug-in-c/
* [Walkthrough: Compiling a Native C++ Program on the Command Line](https://docs.microsoft.com/en-us/cpp/build/walkthrough-compiling-a-native-cpp-program-on-the-command-line?view=msvc-170)
* [Compiler options listed by category](https://docs.microsoft.com/en-us/cpp/build/reference/compiler-options-listed-by-category?view=msvc-170)
  * [/Zi](https://docs.microsoft.com/en-us/cpp/build/reference/z7-zi-zi-debug-information-format?view=msvc-170)

## Line Drawing

* https://github.com/miloyip/line "2D Line Drawing Samples" Bresenham, Anti-aliasing by super sampling, Anti-aliasing by SDF
* https://stackoverflow.com/questions/24679963/precise-subpixel-line-drawing-algorithm-rasterization-algorithm/24682318#24682318
* http://members.chello.at/~easyfilter/bresenham.html anti-aliased version, also circle and Bezier
* https://en.wikipedia.org/wiki/Line_drawing_algorithm
  * https://en.wikipedia.org/wiki/Bresenham%27s_line_algorithm
  * https://en.wikipedia.org/wiki/Digital_differential_analyzer_(graphics_algorithm)
  * https://en.wikipedia.org/wiki/Xiaolin_Wu%27s_line_algorithm
* Videos - Brian Will
  * [2D Graphics Algorithms \(part 1 of 2\)\.mp4 \- YouTube](https://www.youtube.com/watch?v=bfvmPa9eWew&list=WL&index=2)
  * [2D Graphics Algorithms \(part 2\) \- YouTube](https://www.youtube.com/watch?v=IDFB5CDpLDE&list=WL&index=3)
  * [2D Algorithms \- part 3 \- YouTube](https://www.youtube.com/watch?v=FS2tNlEAm7Q)
* Videos - Abdul Bari
  * [DDA Line Drawing Algorithm \- Computer Graphics \- YouTube](https://www.youtube.com/watch?v=W5P8GlaEOSI&list=WL&index=4)
  * [Bresenham's Line Drawing Algorithm \- YouTube](https://www.youtube.com/watch?v=RGB-wlatStc&list=WL&index=5&t=127s)

# Windows APIs
* https://docs.microsoft.com/en-us/windows/win32/gdiplus/-gdiplus-about-gdi--about GDI+
* https://docs.microsoft.com/en-us/windows/win32/gdiplus/-gdiplus-drawing-a-line-use
  * https://docs.microsoft.com/en-us/windows/win32/gdiplus/-gdiplus-drawing-a-string-use
* https://docs.microsoft.com/en-us/windows/win32/gdiplus/-gdiplus-using-a-pen-to-draw-lines-and-shapes-use
* https://docs.microsoft.com/en-us/windows/win32/gdiplus/-gdiplus-using-a-brush-to-fill-shapes-use
* https://docs.microsoft.com/en-us/windows/win32/gdiplus/-gdiplus-alpha-blending-lines-and-fills-use
* https://docs.microsoft.com/en-us/windows/win32/gdiplus/-gdiplus-constructing-and-drawing-curves-use
* https://docs.microsoft.com/en-us/windows/win32/gdiplus/-gdiplus-filling-shapes-with-a-gradient-brush-use
* https://docs.microsoft.com/en-us/windows/win32/gdiplus/-gdiplus-constructing-and-drawing-paths-use
* https://docs.microsoft.com/en-us/windows/win32/gdiplus/-gdiplus-using-graphics-containers-use
* https://docs.microsoft.com/en-us/windows/win32/gdiplus/-gdiplus-transformations-use
* .
* https://docs.microsoft.com/en-us/windows/win32/gdiplus/-gdiplus-antialiasing-with-lines-and-curves-about

## 2D Libraries - Blend2D

* Looks like Cairo Graphics is not maintained
* Other ones...

We are going to use
* Blend2d https://blend2d.com/
* https://blend2d.com/doc/build-instructions.html
* https://blend2d.com/doc/getting-started.html
* .
* https://training.github.com/downloads/submodule-vs-subtree-cheat-sheet/
* `cd dependencies`
* clone
  * `git clone https://github.com/asmjit/asmjit`
  * `git clone https://github.com/blend2d/blend2d`
* submodule
  * `git submodule add https://github.com/asmjit/asmjit`
  * `git submodule add https://github.com/blend2d/blend2d`
* `cd blend2d`
* `mkdir build`
* `cd build`
* `cmake .. -DBLEND2D_STATIC=true`
  * Detects the compiler automatically ("Building for: Visual Studio 17 2022" for my case)
  * Expects asmjit to be at `dependencies/blend2d/../asmjit`
  * `BLEND2D_TARGET_TYPE=STATIC` creates a `.lib` file instead of a `.dll` file.
  * Note that `build` is already in blend2d's `.gitignore`. Therefore generated files do not affect the version control. ^^
* `cmake --build . --config Release` compiles/builds project
* ends with
  * `blend2d.vcxproj -> C:\Users\vug\Documents\repos\blend2d\build\Release\blend2d.lib` a 3MB lib file is there
  * `Building Custom Rule C:/Users/vug/Documents/repos/graphics-stuff/dependencies/blend2d/CMakeLists.txt` This can be used to include Blend2d in a project as a CMake dependency.

Now that we have blend2d.lib, use it in a project
* `#define BL_STATIC` in source code or in compilation arguments
* `#include <blend2d.h>`
* Create image `BLImage img(480, 480, BL_FORMAT_PRGB32);`
* Create context `BLContext ctx(img);`
* Use context members for drawing
* write to a file `img.writeToFile("bl-getting-started-1.png", codec);`

compile
* `cl /W4 /EHsc main.cpp /I../dependencies/blend2d/src ../dependencies/blend2d/build/Release/blend2d.lib /MD`. 
  * `MD` links to `msvcrt.lib`.
  * `/I../../blend2d/src` for include folders for header files
  * https://stackoverflow.com/questions/34085205/unresolved-external-symbol-for-imp-fputws-imp-towupper-in-visual-studio "vc/lib/msvcrt.lib. The library that automatically gets linked when you compile with /MD, the default"
  * https://gitter.im/blend2d/blend2d?at=5dff6798e0131f50c988e58f
  * https://docs.microsoft.com/en-us/cpp/c-runtime-library/crt-library-features
  * https://docs.microsoft.com/en-us/cpp/build/reference/cl-invokes-the-linker
  * https://docs.microsoft.com/en-us/cpp/build/reference/link-pass-options-to-linker

## MiniFB

I needed a "window manager" just to render a pixel buffer in a window cross-platform. Though about using GLFW, but that then thought writing OpenGL code to display an image would be an overkill. Then figured to search for "window manager pixel buffer" or something and arrived to https://github.com/emoon/minifb I think it still uses OpenGL, but at least I don't have to write that part of the functionality, it's well abstracted.

```
mkdir build
cd build
cmake .. -L # lists build options
```

following are for Windows

```
CMAKE_CONFIGURATION_TYPES:STRING=Debug;Release # means, I can build the project in debug or release mode
CMAKE_INSTALL_PREFIX:PATH=C:/Program Files (x86)/MiniFB
MINIFB_AVOID_CPP_HEADERS:BOOL=OFF
MINIFB_BUILD_EXAMPLES:BOOL=ON
USE_OPENGL_API:BOOL=ON
```

* https://cmake.org/cmake/help/latest/variable/CMAKE_CONFIGURATION_TYPES.html
  * https://stackoverflow.com/questions/16851084/how-to-list-all-cmake-build-options-and-their-default-values
* to build without IDE as usual `cmake --build . --config Release`

## Processing++

* VS Code CPP
  * https://code.visualstudio.com/docs/cpp/c-cpp-properties-schema-reference
  * https://code.visualstudio.com/docs/cpp/customize-default-settings-cpp
* Processing
  * https://processing.org/reference
  * https://processing.org/examples/
### translations
* Environment
  * https://processing.org/reference/size_.html
* Shape
  * Attributes
    * + https://processing.org/reference/rectMode_.html
    * + https://processing.org/reference/ellipseMode_.html
  * 2D Primitives
    * + https://processing.org/reference/circle_.html
    * + https://processing.org/reference/ellipse_.html
    * https://processing.org/reference/point_.html
    * ...https://processing.org/reference/rect_.html
    * + https://processing.org/reference/square_.html
* Color
  * Setting
    * ...https://processing.org/reference/background_.html (needs image)
    * ...https://processing.org/reference/colorMode_.html
    * https://processing.org/reference/fill_.html
    * https://processing.org/reference/noFill_.html
    * https://processing.org/reference/noStroke_.html
    * https://processing.org/reference/stroke_.html
* hiding symbols from a header -> not possible without c++20 modules
  * https://stackoverflow.com/questions/13903280/hide-contents-of-third-party-c-header-file
  * https://softwareengineering.stackexchange.com/questions/236377/splitting-and-hiding-headers-in-a-static-library
  * https://stackoverflow.com/questions/70201710/how-to-hide-functions-in-c-header-files
* having variables in a namespace in a header and use it in multiple CPP files via `extern`
  * http://www.cplusplus.com/forum/beginner/135454/ "extern versus namespace"
  * https://stackoverflow.com/questions/28413662/extern-variable-in-namespace-c
  * https://gamedev.net/forums/topic/471620-c-how-to-extern-a-namespace/4096962/
  * https://docs.microsoft.com/en-us/cpp/error-messages/tool-errors/linker-tools-error-lnk2005?view=msvc-170
  * https://stackoverflow.com/questions/30501919/error-lnk2005-already-defined-in-obj

## Color stuff

* https://github.com/berendeanicolae/ColorSpace (simple interface)
  * https://babelcolor.com/index_htm_files/A%20review%20of%20RGB%20color%20spaces.pdf
* https://github.com/dmilos/color this one is actively developed, but a bit too complex.
* https://github.com/jgreitemann/colormap colormaps from other famous libraries
* https://bottosson.github.io/
  * https://bottosson.github.io/posts/oklab/
    * https://bottosson.github.io/posts/oklab/#converting-from-linear-srgb-to-oklab C++ logic for conversion
    * https://bottosson.github.io/posts/colorwrong/#what-can-we-do%3F sRGB <-> linear conversion logic
  * https://bottosson.github.io/posts/colorpicker/ "Okhsv and Okhsl: Two new color spaces for color picking"
* https://docs.microsoft.com/en-us/cpp/build/walkthrough-creating-and-using-a-static-library-cpp
* https://stackoverflow.com/questions/605686/how-to-write-a-multiline-command
  * https://docs.microsoft.com/en-us/cpp/error-messages/tool-errors/linker-tools-error-lnk1561 <- missing entry point is not a problem with static libraries
* https://stackoverflow.com/questions/1260748/how-do-i-remove-a-submodule/21211232#21211232

For generating a static library into a `.lib` file, first generate OBJ files:

```
cl /c /EHsc src\ColorSpace.cpp src\Comparison.cpp src\Conversion.cpp
```

then link them into LIB file via `lib.exe` (`bld/` is in `.gitignore`)

```
lib ColorSpace.obj Comparison.obj Conversion.obj /out:bld\ColorSpace.lib
```

## Mesh Processing

Libraries
* OpenMesh https://www.graphics.rwth-aachen.de/software/openmesh/
  * https://www.graphics.rwth-aachen.de/media/papers/openmesh1.pdf
  * https://www.graphics.rwth-aachen.de/media/openmesh_static/Documentations/OpenMesh-Doc-Latest/index.html Documentation
  * https://www.graphics.rwth-aachen.de/media/openmesh_static/Documentations/OpenMesh-Doc-Latest/a05908.html Halfedge data structure
  * https://www.graphics.rwth-aachen.de/media/openmesh_static/Documentations/OpenMesh-Doc-Latest/a05936.html Tutorials
* http://www.open3d.org/
  * https://github.com/isl-org/Open3D
  * http://www.open3d.org/docs/release/cpp_api.html
  * http://www.open3d.org/docs/0.11.0/cpp_api/classopen3d_1_1geometry_1_1_half_edge_triangle_mesh.html
  * https://www.open3d.org/docs/release/tutorial/geometry/half_edge_mesh.html (Python?)
* "The Computational Geometry Algorithms Library" https://www.cgal.org/
  * https://github.com/CGAL/cgal
  * https://doc.cgal.org/latest/Manual/packages.html#PkgHalfedgeDS
  * https://doc.cgal.org/latest/Manual/tutorial_hello_world.html
  * https://www.ics.uci.edu/~dock/manuals/cgal_manual/HalfedgeDS/Chapter_main.html
* https://github.com/pmp-library/pmp-library ?
* https://www.meshlab.net/
  * https://github.com/cnr-isti-vclab/meshlab ?

```
cd dependencies
git submodule add https://gitlab.vci.rwth-aachen.de:9000/OpenMesh/OpenMesh.git
cd ..    # (?)
git submodule update --init --recursive

cd dependencies\OpenMesh\
mkdir build
cd build
cmake .. -DCMAKE_BUILD_TYPE=Release -DBUILD_APPS=OFF

cl /W4 /EHsc cube.cpp /I"../dependencies/OpenMesh/src" ../dependencies/OpenMesh/build/Build/lib/OpenMeshCore.lib /MD /D_USE_MATH_DEFINES
```
got errors about missing function definitions or something. Gave up on building myself.


## Computer Graphics Courses
* https://github.com/danielepanozzo/cg "Graduate Computer Graphics, CSCI-GA 2270-001 Fall 2021"
  * https://cs.nyu.edu/~panozzo//cg/
* http://courses.cms.caltech.edu/cs171/ "Caltech Introduction to Computer Graphics"
* https://cs184.eecs.berkeley.edu/sp19 "Computer Graphics and Imaging UC Berkeley CS184/284A"
  * https://cs184.eecs.berkeley.edu/sp19/article/15/the-half-edge-data-structure
* Prof Keene's Course
* Prof Cem Yuksel's Course
* https://www.cis.upenn.edu/~cis460/16fa/syllabus.html Introduction to Computer Graphics CIS 460/560
