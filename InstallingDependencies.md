# Dependencies
+ Eigen3
+ CImg
+ CGAL
+ Python
+ Boost-python
+ NumPy
+ Scipy
+ Matplotlib

## Installing dependencies on Debian/Ubuntu
If your distribution is sufficiently recent, you can simply use :
``` sh
sudo apt-get install <package-name>
```

## Installing dependencies using Homebrew (OSX / Linux)
For OSX, old Linux versions or systems where you are not root you can install the missing dependencies localy with homebrew/linuxbrew, which provides up-to-date versions of the libraries used by PyMongeAmpere. The webpages of [homebrew](http://brew.sh/) and [linuxbrew](https://github.com/Homebrew/linuxbrew) provide more information and installation instructions. On OSX, you have to install [xQuartz](http://www.xquartz.org/) beforehand. Then run:

```sh
brew install <package-name>
```

NB: If the compiler of the host machine doesn't support c++11, you can use the homebrew compiler chain instead. Check the instructions on the [Standalone-Installation](https://github.com/Homebrew/linuxbrew/wiki/Standalone-Installation) website.