Functional Programming refers to the style of building apps that avoids changing-state and mutable data. 

Pure functions are crucial for functional programming, as they return the same result if given the same arguments, and do not cause any observable side-effects in other areas of the code. We should not be using global objects that are not passed as function parameters if we are striving for function purity. Similarly, in a pure function we would not access external files whose contents may change.

Random generator functions are also impure, as their output will constantly change.

One huge benefit of pure functions is easier/more reliable testing.