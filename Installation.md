# Precompiled binaries

Precompiled executables (currently for Windows and Mac OS X) are available in the binaries subdirectory. Download the executable and copy it to your path. Type `echo $PATH` from a terminal on UNIX style platforms (including Mac) to see your path. On Windows, type `path` from a DOS prompt.

Note: Windows installations require [Cygwin]<http://www.cygwin.com/>. While Cygwin needs to be installed, you may still run *yente* throush DOS.

# From source

*yente* is written in Haskell. To compile from source,

* Install Haskell. The Haskell Platform is recommended: https://www.haskell.org/platform/.
* Cygwin is required on Windows systems: http://www.cygwin.com/.
* Clone this repository.
* Open a terminal shell and cd into the repository root directory. Then, execute the following commands:
    * `cabal sandbox init`
    * `cabal update`
    * `cabal install yente.cabal`
* Copy the binary from the dist subdirectory to your executable path.