### CMAKE
purge your old cmake by following command 
```
sudo apt-get purge cmake
```

Download latest cmake 
```
mkdir cmake
wget --no-check-certificate --quiet -O - https://cmake.org/files/v3.8/cmake-3.8.0.tar.gz | tar --strip-components=1 -xz -C cmake
cd cmake
./bootstrap --prefix=/usr
sudo make -j4 install

```
