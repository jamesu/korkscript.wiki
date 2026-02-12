## Linking in the library

If you are using cmake, you can simply include the korkscript directory to pull in the korkscript library target:

```
cmake_minimum_required(VERSION 3.16)
project(MyProject LANGUAGES CXX)
 CXX)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)
set(KS_PATH "path/to/korkscript")

# Add korkscript as a static lib
set(KS_BUILD_MODE "static" CACHE STRING "korkscript build mode" FORCE)
add_subdirectory(${KS_PATH} EXCLUDE_FROM_ALL)

add_executable(my_project main.cpp)

# Add korkscript include folder
target_include_directories(my_project
  PRIVATE
    ${KS_PATH}/engine
)

# Link in korkscript
target_link_libraries(my_project
  PRIVATE
    korkscript_ks
)
```

If you wish to use the torque console API, also add these files:

```
set(TORQUESIM_SRCS
  ${KS_PATH}/torqueSim/core/idGenerator.cc
  ${KS_PATH}/torqueSim/core/fileStream.cc
  ${KS_PATH}/torqueSim/core/stringUnit.cc
  ${KS_PATH}/torqueSim/core/stringTable.cc
  ${KS_PATH}/torqueSim/core/unicode.cc
  ${KS_PATH}/torqueSim/core/unicode.h
  ${KS_PATH}/torqueSim/console/console.cc
  ${KS_PATH}/torqueSim/console/console.h
  ${KS_PATH}/torqueSim/console/consoleFunctions.cc
  ${KS_PATH}/torqueSim/console/consoleLogger.cc
  ${KS_PATH}/torqueSim/console/consoleLogger.h
  ${KS_PATH}/torqueSim/console/consoleObject.cc
  ${KS_PATH}/torqueSim/console/consoleObject.h
  ${KS_PATH}/torqueSim/console/consoleTypes.cc
  ${KS_PATH}/torqueSim/console/consoleTypes.h
  ${KS_PATH}/torqueSim/console/typeValidators.cc
  ${KS_PATH}/torqueSim/sim/dynamicTypes.cc
  ${KS_PATH}/torqueSim/sim/scriptObject.cc
  ${KS_PATH}/torqueSim/sim/simBase.cc
  ${KS_PATH}/torqueSim/sim/simBase.h
  ${KS_PATH}/torqueSim/sim/simDictionary.cc
  ${KS_PATH}/torqueSim/sim/simDictionary.h
  ${KS_PATH}/torqueSim/sim/simFiberManager.cc
  ${KS_PATH}/torqueSim/sim/simFiberManager.h
  ${KS_PATH}/torqueSim/sim/simManager.cc
  ${KS_PATH}/torqueSim/platform/platformStrings.cc
  ${KS_PATH}/torqueSim/platform/platformThread.cc
  ${KS_PATH}/torqueSim/platform/platformNetAsync.cc
  ${KS_PATH}/torqueSim/platform/platformNetwork.cc
  ${KS_PATH}/torqueSim/platform/platformTelnet.cc
)
```

Also add `${KS_PATH}/torqueSim` to your include path.

## Torque API

This provides an interface similar to the binding API used in the torque game engine. Note that this only supports a single VM instance with no custom configuration.

```
#include "platform/platform.h"
#include "console/console.h"
#include <stdio.h>

// Logger function
void MyLogger(ConsoleLogEntry::Level level, const char *consoleLine)
{
	printf("%s\n", consoleLine);
}

int main(int argc, char **argv)
{
	Con::init();
        Sim::init();
	Con::addConsumer(MyLogger, nullptr);

	Con::evaluatef("echo(\"Hello world\" SPC TorqueScript SPC is SPC amazing);");

	return 1;
}
```

NOTE: this API is just an example wrapper. Its also missing a few useful apis relating to process control and file io - you will likely need to complete implementations in:

```
  ${KS_PATH}/platform/platformProcess.cc
  ${KS_PATH}/platform/platformFileIO.cc
```

Currently there are plans to provide a better fleshed out interface to incorporate these APIS without needing to add more code.

## Low-Level API

This API provides the most flexibility, although it can be a bit more verbose. Hooks need to be provided for:

* Looking up objects
* Creating object instances

```
// TODO
```