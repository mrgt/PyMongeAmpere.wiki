Welcome to the PyMongeAmpere wiki!

## Getting started

First of all, you have to download [MongeAmpere](https://github.com/mrgt/MongeAmpere). Note that it's not necessary to compile it. Then go into the same directory as MongeAmpere and type in a terminal:

``` sh
git clone https://github.com/mrgt/PyMongeAmpere.git
cd PyMongeAmpere && git submodule update --init --recursive
```

Once you have installed all the dependencies, as explained [here](InstallingDependencies), building is rather straightforward. Create a out-of-source build folder and then configure (using cmake) and build :


``` sh
cd /path/to/PyMongeAmpere/..
mkdir PyMongeAmpere-build && cd PyMongeAmpere-build
cmake ../PyMongeAmpere
make
```

## Examples

The directory `examples/` contains several examples on how to use the PyMongeAmpere API. To check that everything works properly you can try the following command, which by default produces and displays an optimized sampling of the [Lena picture](http://en.wikipedia.org/wiki/Lenna):

```sh
cd examples
python /path/to/PyMongeAmpere-build/bluenoise.py
```
