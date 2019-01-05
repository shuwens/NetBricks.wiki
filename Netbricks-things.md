# Tests

### ./build.sh run delay-no-ports

This current gives me a no compiler error:

```bash
The C compiler identification is GNU 7.3.0
-- The CXX compiler identification is unknown
-- Check for working C compiler: /usr/bin/cc
-- Check for working C compiler: /usr/bin/cc -- works
-- Detecting C compiler ABI info
-- Detecting C compiler ABI info - done
-- Detecting C compile features
-- Detecting C compile features - done
CMake Error at CMakeLists.txt:12 (project):
  No CMAKE_CXX_COMPILER could be found.

  Tell CMake where to find the compiler by setting either the environment
  variable "CXX" or the CMake cache entry CMAKE_CXX_COMPILER to the full path
  to the compiler, or to the compiler name if it is in the PATH.


-- Configuring incomplete, errors occurred!
See also "/home/vagrant/git/netbricks/3rdparty/tools/libunwind/CMakeFiles/CMakeOutput.log".
See also "/home/vagrant/git/netbricks/3rdparty/tools/libunwind/CMakeFiles/CMakeError.log".
```