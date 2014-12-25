Welcome to the PyMongeAmpere wiki!

First of all, you have to download [MongeAmpere](https://github.com/mrgt/MongeAmpere). It's not necessary to compile it but PyMongeAmpere must be located in the same repository.

Once you have installed all the dependencies, as explained [here](InstallingDependencies), building is rather straightforward. Create a out-of-source build folder:

``` sh
cd path/to/PyMongeAmpere/..
mkdir PyMongeAmpere-build
cd PyMongeAmpere-build
git submodule update --init --recursive
```

Configure and build:

``` sh
cmake ../PyMongeAmpere
```

``` sh
make
```