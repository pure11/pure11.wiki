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

```
make debug CXXFLAGS=-I/usr/local/include LDFLAGS="-L /usr/local/lib -lboost_system -lboost_thread -lcppnetlib-uri -lcppnetlib-client-connections"
```
