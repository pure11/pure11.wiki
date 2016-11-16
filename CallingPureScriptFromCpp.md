* Math.purs
```Haskell
module Math.Integer where

  import Prelude
  
  fib :: Int -> Int
  fib 0 = 0
  fib 1 = 1
  fib n = fib (n - 2) + fib (n - 1)

  add2 :: Int -> Int -> Int
  add2 x y = x + y
```
* mymain.cpp
```C++
#include <iostream>
#include "Math/Integer/Integer.hh"

using namespace Math_Integer;

int main() {

  int n = 10;
  
  int result = fib(n);
  
  std::cout << "fib(" << n << ") = " << result << std::endl;
  
  result = add2(n, n);

  // Note: the curried version is available too as $add2(n)(n)

  std::cout << n << " + " << n << " = " << result << std::endl;

  return 0;
}
```