* Main.purs
```PureScript
module Main where
  import Prelude
  import Control.Monad.Eff.Console

  foreign import cos :: Number -> Number
  
  angle :: Number
  angle = 1.0466 
  
  main = do
    log $ "Get the cosine of angle (radians) " ++ show angle ++ ": "
    print $ cos angle
```
* Main.hh
```C++
#include <cmath>
```
