* Main.purs
```PureScript
module Main where
  import Prelude
  import Control.Monad.Eff
  import Control.Monad.Eff.Console

  foreign import data HTTP :: !
  foreign import get :: forall e. (String -> String) -> Eff (http :: HTTP | e) String
  
  mkURL :: String -> String
  mkURL proto = proto ++ "www.example.com"
  
  main = do
    log "About to call C++"
    response <- get mkURL
    print response
    log "Done!"
```

* Main.hh
```C++
namespace Main {
  using namespace PureScript;
  auto get(const any& f) -> any;
}
```

* Main.cc
```C++
#include <boost/network/protocol/http/client.hpp>
#import "PureScript/PureScript.hh"

namespace Main {
  using namespace PureScript;
  using namespace boost::network;

  auto get(const any& f) -> any {
    return [=]() -> any { 
      http::client client;
      const std::string url = f("http://"); // calls back into PureScript
      http::client::request request(url);
      request << header("Connection", "close");
      http::client::response response = client.get(request);
      const std::string responseBody = body(response);
      return responseBody;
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
set (CMAKE_CXX_FLAGS ${CMAKE_CXX_FLAGS} "-std=c++11 -DDEBUG -I/usr/local/include")
set (CMAKE_EXE_LINKER_FLAGS ${CMAKE_EXE_LINKER_FLAGS} "-L /usr/local/lib -lboost_system -lboost_thread -lcppnetlib-uri -lcppnetlib-client-connections")
```