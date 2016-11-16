* Main.purs
```PureScript
module Main where
  import Prelude
  import Control.Monad.Eff
  import Control.Monad.Eff.Console

  foreign import data GUI :: !

  foreign import uiApp :: (String -> String) -> forall e. Eff (gui :: GUI | e) Unit

  mkTitle :: String -> String
  mkTitle prefix = prefix ++ "This is a test"

  main = do
    log "Starting Cocoa application..."
    uiApp mkTitle
```
* Main.hh
```C++
namespace Main {
  using namespace PureScript;
  auto uiApp(const any&) -> any;
}
```
* Main.mm
```Objective-C
#import <Cocoa/Cocoa.h>
#include "PureScript/PureScript.hh"

namespace Main {
  using namespace PureScript;

  auto uiApp(const any& f) -> any {
    return [=]() -> any {
      @autoreleasepool {
        [NSApplication sharedApplication];
        NSAlert * alert = [NSAlert new];
        [alert addButtonWithTitle:@"OK"];
        [alert addButtonWithTitle:@"Cancel"];

        // Calls into PureScript to get title string. Note that the 'stringWithUTF8String'
        // conversion is for C++/ObjC integration, and not due to PureScript's FFI.
        //
        [alert setMessageText:[NSString stringWithUTF8String: f("Title: ").cast<const char*>()]];

        [alert setAlertStyle:NSWarningAlertStyle];
        return [alert runModal];
      }
    };
  }
}
```
* CMakeLists.txt
```CMake
cmake_minimum_required (VERSION 3.0)
project (Main)
file (GLOB_RECURSE SRCS *.cc)
file (GLOB_RECURSE MSRCS *.mm)
file (GLOB_RECURSE HDRS *.hh)
add_executable (Main ${SRCS} ${MSRCS} ${HDRS})
include_directories (${CMAKE_CURRENT_SOURCE_DIR})
set (CMAKE_CXX_FLAGS ${CMAKE_CXX_FLAGS} "-std=c++11 -DDEBUG")
set (CMAKE_EXE_LINKER_FLAGS ${CMAKE_EXE_LINKER_FLAGS} "-framework Cocoa")
```
