## Links to other packages

* [java.math.BigDecimal](http://docs.oracle.com/javase/8/docs/api/java/math/BigDecimal.html), [OpenJDK source code](https://github.com/openjdk-mirror/jdk/tree/jdk8u/jdk8u/master/test/java/math/BigDecimal), [OpenJDK tests](https://github.com/openjdk-mirror/jdk/tree/jdk8u/jdk8u/master/test/java/math/BigDecimal)
* [math/big Float](http://golang.org/pkg/math/big/#Float)
* [decimal.Decimal](https://docs.python.org/3/library/decimal.html)

## Useful links from http://speleotrove.com/decimal/

* [General Decimal Arithmetic Testcases](http://speleotrove.com/decimal/dectest.html)
  * [Operations](http://speleotrove.com/decimal/dtfile.html#ops)
  * [Conditions](http://speleotrove.com/decimal/dtfile.html#condition)
* [General Decimal Arithmetic Specification](http://speleotrove.com/decimal/decarith.html)
  * [Model](http://speleotrove.com/decimal/damodel.html)
  * [String conversions](http://speleotrove.com/decimal/daconvs.html)
  * [Arithmetic operations](http://speleotrove.com/decimal/daops.html)

## Special values

| type                 | NaN | sNaN | qNaN | Infinity | +Infinity | -Infinity | 0 | -0 | +0 |
|----------------------|:---:|:----:|:----:|:--------:|:---------:|:---------:|:-:|:--:|:--:|
| java.math.BigDecimal |  -  |   -  |   -  |     -    |     -     |     -     | + |  - |  - |
| decimal.Decimal      |     |   +  |   +  |          |     +     |     +     |   |  + |  + |
| math/big Float       |  -  |   -  |   -  |          |     +     |     +     |   |  + |  + |
| decnumber            |  ?  |   +  |   +  |     ?    |     +     |     +     | ? |  + |  + |