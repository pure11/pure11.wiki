* Main.purs
```Haskell
module Main where
  import Prelude
  import Control.Monad.Eff
  import Control.Monad.Eff.Console

  foreign import data GUI :: !

  type ConsoleEff = forall e. Eff (console :: CONSOLE | e) Unit

  foreign import uiApp :: (Int -> ConsoleEff) -> forall e. Eff (gui :: GUI | e) Unit

  logUserSelection :: Int -> ConsoleEff
  logUserSelection code = do
    log $ "User selection code is " ++ show code

  main = do
    log "Starting Qt application..."
    uiApp logUserSelection
```
* Main.hh
```C++
namespace Main {
  using namespace PureScript;
  auto uiApp(const any&) -> any;
}
```
* Main.cc
```C++
#include <QApplication>
#include <QMessageBox>
#include "PureScript/PureScript.hh"

namespace Main {
  using namespace PureScript;

  auto uiApp(const any& f) -> any {
    return [=]() -> any {
      int argc = 0;
      QApplication app(argc, nullptr);
      QMessageBox msgBox;
      msgBox.setText("This is a test");
      msgBox.setStandardButtons(QMessageBox::Save | QMessageBox::Discard | QMessageBox::Cancel);
      msgBox.setDefaultButton(QMessageBox::Save);

      // Use Qt signals/slots to attach lambda which calls PureScript eff function
      //
      QObject::connect( &msgBox, &QMessageBox::finished, [=](int result) { f(result)(); } );

      msgBox.show();
      return app.exec();
    };
  }
}
```
* CMakeLists.txt
```CMake
cmake_minimum_required (VERSION 3.0)
project (Main)
file (GLOB_RECURSE SRCS *.cc)
file (GLOB_RECURSE HDRS *.hh)
add_executable (Main ${SRCS} ${HDRS})
include_directories (${CMAKE_CURRENT_SOURCE_DIR})
set (CMAKE_CXX_FLAGS ${CMAKE_CXX_FLAGS} "-std=c++11 -DDEBUG")

set (CMAKE_PREFIX_PATH "/opt/Qt5.5.0/5.5/clang_64")
find_package(Qt5Widgets)
target_link_libraries(Main Qt5::Widgets)
```