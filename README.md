# Computer graphics exercises

C++ and GLSL coursework covering image processing, ray tracing, and real-time rendering. Each exercise sheet has its own files and build instructions where available.

## Exercise guide

| Sheet | Where to start |
| --- | --- |
| [01](aufgaben_blatt_01/) | C++17 exercises on functions, containers, resource management, and compilation across multiple files |
| [02](aufgaben_blatt_02_/) | [Image processing commands](aufgaben_blatt_02_/readme.txt) and sample images for color conversion and manipulation |
| [03](aufgaben_blatt_3/) | Analytical geometry notes and C++ scene objects |
| [04](aufgabe_4/) | [Ray intersections and lighting](aufgabe_4/code/main.cpp) with a [reference render](aufgabe_4/referenz.png) |
| [05](aufgabe5/) | Exercise sheet and written work |
| [07](aufgaben_blatt_7/) | [Local instructions](aufgaben_blatt_7/Readme.txt), input assets, and GLFW code |
| [08](aufgaben_batt_8/) | Rendering code and a [tree impostor vertex shader](aufgaben_batt_8/vert_tree_imposter.glsl) |

## Build the first exercise

From the repository root, use CMake 3.10 or newer and a C++17 compiler.

```sh
cmake -S aufgaben_blatt_01 -B build/01
cmake --build build/01 --target aufgabe_1
```

With a single-configuration generator on Linux or macOS, run `./build/01/aufgabe_1`. Enter a radius of `2` to get a circle area of `12.56`.

For a quick check with GCC alone, compile the same example directly.

```sh
g++ -std=c++17 aufgaben_blatt_01/aufgabe_1/code/01_simple_functions.cpp -o circle
./circle
```

## Reading the ray tracer

Sheet 04 traces rays through the scene and targets a file named `result.ppm`. Compare the [lighting calculations](aufgabe_4/code/main.cpp) with the [reference image](aufgabe_4/referenz-hd.png). The current source fails to compile with GCC because it accesses named fields such as `k_a` on a `std::tuple`. Use sheet 01 above for a working first build.
