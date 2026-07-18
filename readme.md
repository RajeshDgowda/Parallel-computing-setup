# Parallel Computing Lab Setup

## 1. Install Compiler for Windows (MinGW-w64)

MinGW-w64 is a development toolchain that provides a version of the GCC compiler for Windows. This is necessary because Windows does not come with a built-in C/C++ compiler that supports OpenMP, so we install this to get the required tools.

1. Download and run the MSYS2 installer from [msys2.org](http://msys2.org/).
2. Open the MSYS2 terminal and run:
   ```
   pacman -Syu
   ```
3. Install the toolchain with:
   ```
   pacman -S --needed base-devel mingw-w64-ucrt-x86_64-toolchain
   ```
4. Add the compiler to your Windows PATH. This is typically:
   ```
   C:\msys64\ucrt64\bin
   ```
   
## 2. Compile & Run

### Compile the Code

The easiest method is to use the build task. With your `.c` file open, press `Ctrl+Shift+B`.

Alternatively, you can compile manually from the terminal. For a file named `my_program.c`, the command is:

```
gcc -fopenmp my_program.c -o my_program
```

### Run the Executable

After a successful compilation, an executable file is created. Run it from the terminal:

**On Windows**
```
./my_program.exe
```

**On cmd**
```
myprogram
```

Before compiling your OpenMP programs, let's verify that everything is installed correctly.

### Check GCC Installation
Open your terminal (MSYS2 or Command Prompt) and run:
```
gcc --version
```
You should see version information for GCC (should be 10.x or higher).

### Check OpenMP Support
```
gcc -fopenmp -v
```
This should show that OpenMP is enabled without errors.
