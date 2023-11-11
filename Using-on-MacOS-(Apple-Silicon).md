Install required packages from Homebrew - libao, mpg123

Add the following code to `CMakeLists.txt`

```cmake
include_directories(/opt/homebrew/Cellar/libao/1.2.2/include)
include_directories(/opt/homebrew/Cellar/mpg123/1.31.3/include)
link_directories(/opt/homebrew/Cellar/libao/1.2.2/lib)
link_directories(/opt/homebrew/Cellar/mpg123/1.31.3/lib)
```

Update the path to match the version you are installing

If the build fail, edit the following line to
```cmake
set(CMAKE_CXX_FLAGS "-Wall -Wextra -Wno-unused-result -Wno-unused-variable -O3 -lm -pthread")
```
(Remove -fconcepts)

Make sure to use clang, gcc may have problem with arm64

## Useful link
- Fix linker failed: https://apple.stackexchange.com/questions/414622/installing-a-c-c-library-with-homebrew-on-m1-macs