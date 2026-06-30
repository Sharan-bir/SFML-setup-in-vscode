# SFML Starter (C++ / CMake)

A minimal SFML project built with CMake on Windows using the MSYS2 UCRT64 toolchain.

## Prerequisites

- [MSYS2](https://www.msys2.org) installed (default path `C:\msys64`)
- Open the **MSYS2 UCRT64** terminal and install the toolchain, SFML, CMake, and Ninja:

```bash
pacman -Syu
pacman -S --needed base-devel mingw-w64-ucrt-x86_64-toolchain
pacman -S mingw-w64-ucrt-x86_64-sfml
pacman -S mingw-w64-ucrt-x86_64-cmake mingw-w64-ucrt-x86_64-ninja
```

Make sure `C:\msys64\ucrt64\bin` is on your Windows **PATH** so the compiler and SFML DLLs are found.

## Project structure

```
.
├── CMakeLists.txt
├── main.cpp
└── README.md
```

## Build

From the project folder in the **UCRT64** terminal:

```bash
cmake -B build -G Ninja
cmake --build build
```

- `cmake -B build` configures the project (re-run only after editing `CMakeLists.txt`).
- `cmake --build build` compiles and produces `build/main.exe`.

## Run

```bash
./build/main.exe
```

A window titled **"SFML works!"** should open.

## Notes

- This project targets **SFML 3.x** (the current MSYS2 version). For SFML 2.x, change the `find_package` line in `CMakeLists.txt` to `find_package(SFML 2 ...)` and update the source to the 2.x API.
- Always compile C++ with `g++`, not `gcc`.
- The `build/` folder is generated — it is excluded from git via `.gitignore`.