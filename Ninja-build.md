mkdir build-debug
cd build-debug/
cmake -G Ninja -DCMAKE_BUILD_TYPE=Relase -S  ..
cmake --build .