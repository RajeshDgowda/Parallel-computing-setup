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
5. Create a `tasks.json` file in your `.vscode` folder to tell VS Code how to compile your program with the `-fopenmp` flag:

   ```json
   {
     "version": "2.0.0",
     "tasks": [
       {
         "label": "C/C++: Build with OpenMP",
         "type": "shell",
         "command": "gcc",
         "args": [
           "-g",
           "-fopenmp",
           "${file}",
           "-o",
           "${fileDirname}/${fileBasenameNoExtension}"
         ],
         "group": {
           "kind": "build",
           "isDefault": true
         }
       }
     ]
   }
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

**On Mac**
```
./myprogram
```

## 3. Compile & Run MPI Programs

### Install MPI via MSYS2 

If you're already using the MSYS2/MinGW-w64 setup from Step 1, you can install MPI directly through `pacman` instead of using the standalone MS-MPI installers below:

1. Open the MSYS2 terminal and refresh the package database:
   ```
   pacman -Sy
   ```
2. Install the MS-MPI package for the UCRT64 environment:
   ```
   pacman -S mingw-w64-ucrt-x86_64-msmpi
   ```
3. (Optional) Verify the installed files with:
   ```
   pacman -Ql mingw-w64-ucrt-x86_64-msmpi
   ```
4. Make sure `C:\msys64\ucrt64\bin` is on your Windows PATH (it should already be there from Step 1) — this is where `mpicc` and `mpiexec` will be located.

### Install MS-MPI (Windows)

Windows does not ship with an MPI implementation, so `mpicc` and `mpiexec` won't work until you install Microsoft MPI. MS-MPI comes as two separate installers — the **runtime** (needed to run MPI programs) and the **SDK** (needed to compile them):

1. Go to the [Microsoft MPI download page](https://www.microsoft.com/en-us/download/details.aspx?id=105289) and download both files:
   - `MSMpiSetup.exe` (the runtime)
   - `msmpisdk.msi` (the SDK, needed for compiling)
2. Run `MSMpiSetup.exe` and complete the installation.
3. Run `msmpisdk.msi` and complete the installation.
4. Add the MS-MPI folders to your Windows PATH environment variable. The default install locations are typically:
   ```
   C:\Program Files\Microsoft MPI\Bin
   C:\Program Files (x86)\Microsoft SDKs\MPI
   ```
   To add these:
   - Search for **"Edit the system environment variables"** in the Start menu and open it.
   - Click **Environment Variables**.
   - Under **System variables** (or **User variables**), select `Path` and click **Edit**.
   - Click **New** and add each path above as a separate entry.
   - Click **OK** on all windows to save.
5. Open a **new** terminal window (so the updated PATH takes effect) and verify the install:
   ```
   mpiexec -help
   ```

### Compile the Code

For a file named `MPIdeadlock.c`, the command is:

```
mpicc MPIdeadlock.c -o MPIdeadlock
```

### Run the Executable

Run it using `mpiexec`, specifying the number of processes with `-n`:

```
mpiexec -n 2 MPIdeadlock.exe
```