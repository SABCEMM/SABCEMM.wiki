# Working on a Mac

Since a Mac is a Unix based system, SABCEMM will work fine here. You have to install [Xcode](https://developer.apple.com/xcode/) and the Xcode command line tools. Run `xcode-select --install` in your command line after installing Xcode to install them. Afterwards open Xcode and agree to the License Agreement.

If necessary `cmake` can be installed from [Homebrew](https://brew.sh/index_de.html) or [MacPorts](https://www.macports.org).

# Working on a Windows

To work with the SABCEMM framework on a Windows few things have to be considered. We try to keep SABCEMM as portable as possible, however we do not test on windows machines regularly. If you notice any bugs feel free to send us an email and we will look into it.

We suggest using [Visual Studio](https://www.visualstudio.com/) or [CLion](https://www.jetbrains.com/clion/) as an IDE, since they both come with CMake support.

SABCEMM and its test will be put in `build/src` and `build/test`, respectively.

Some of SABCEMM's features need additional libraries. Those features are turned
 off in CMake by default. See the section dependencies for further guidance.
Per default, SABCEMM does not have any dependencies.