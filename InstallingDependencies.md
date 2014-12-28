## Installing dependencies on Debian/Ubuntu
If your distribution is sufficiently recent, you can simply run :
``` sh
sudo apt-get install cmake-curses-gui
sudo apt-get install libeigen3-dev
sudo apt-get install cimg-dev
sudo apt-get install libcgal-dev
sudo apt-get install python-dev
sudo apt-get install libboost-python-dev
sudo apt-get install python-scipy
sudo apt-get install python-matplotlib
```

## Installing dependencies using Homebrew (MacOsX / Linux)
For MacOs X, older Linux versions or systems where you are not root you can install the missing dependences localy via homebrew/linuxbrew, which provides up-to-date versions of the libraries used by MongeAmpere. The webpages of [homebrew](http://brew.sh/) and [linuxbrew](https://github.com/Homebrew/linuxbrew) provide more information and installation instructions. Then run:
``` sh
cd ~/.linuxbrew/Library/Formula
gedit python.rb
```
Add "--enable-shared" to the args variable on line 88 in order to install the dynamic library.
``` sh
brew install python
```
```sh 
brew install boost-python
```
If you encounter compilation problems with boost-python, you can adapt the boost.rb formula as described at the bottom of this page.

```sh
brew install numpy
brew install scipy
brew install matplotlib
brew install pillow
brew install eigen
```
NB1: If the compiler is too old (Gcc < 4.8), you need to use the homebrew compiler chain instead of the one installed on your machine. Check the instructions on the [Standalone-Installation](https://github.com/Homebrew/linuxbrew/wiki/Standalone-Installation) website.

NB2: If you encounter problems with boost-python, you can alternatively install boost libraries with modifications as follow:
``` sh
cd ~/.linuxbrew/Library/Formula
gedit boost.rb
``` 
Remove "python" between the brackets line 175 to include the libboost-python library.
```sh 
brew install boost
``` 