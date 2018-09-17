SABCEMM is not tested/developed/run on a Mac or a Windows computer, since the original developer group is using a variety of linux based computers. This guide will give some tipps, however it is not a full tutorial. In case of any problems please open an [issue](https://github.com/SABCEMM/SABCEMM/issues) so that we may help you.

# Working on a Mac

Since a Mac is a Unix based system, SABCEMM should work here. You have to install [Xcode](https://developer.apple.com/xcode/) and the Xcode command line tools. Run `xcode-select --install` in your command line after installing Xcode to install them. Afterwards open Xcode and agree to the License Agreement.

If necessary `cmake` can be installed from [Homebrew](https://brew.sh/index_de.html) or [MacPorts](https://www.macports.org).

# Working on a Windows

**The Windows operating system is fundamentally different from Linux/Mac. Generally SABCEMM should work on Windows as well, however to save you a lot of trouble it is easier to install a virtual linux machine and work there. You can follow this [guide](https://blog.storagecraft.com/the-dead-simple-guide-to-installing-a-linux-virtual-machine-on-windows/).**

To work with the SABCEMM framework on a Windows few things have to be considered. We try to keep SABCEMM as portable as possible, however we do not test on windows machines regularly.

We suggest using [Visual Studio](https://www.visualstudio.com/) or [CLion](https://www.jetbrains.com/clion/) as an IDE, since they both come with CMake support. An up-to-date compiler with C++ 11 support should be able to compile the software.