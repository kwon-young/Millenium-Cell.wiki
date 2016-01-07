Welcome to the Millenium-Cell wiki!

# Windows build instruction

First download Boost, unpack archive somewhere in your computer : `C:\prog\boost`

Then download vtk source, unpack archive somewhere in your computer : `C:\prog\vtk`.

Build vtk:

```
cd c:\prog
mkdir VTK
cd c:\prog\vtk-src
mkdir build
cd build
cmake-gui ..
```

Choose your prefered compiler and specify the installation directory path, for example :  `c:\prog\VTK`.
Configure, generate, and build.

Put the install directory in the path.

Compile the project:

```
git clone https://github.com/kwon-young/Millenium-Cell.git
cd Millenium-Cell
mkdir build
cmake-gui ..
```

Put the correct path of Boost: `C:\prog\Boost` for example.
Configure, generate, and build.