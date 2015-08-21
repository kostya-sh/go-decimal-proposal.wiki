## Links to other packages

* [java.math.BigDecimal](http://docs.oracle.com/javase/8/docs/api/java/math/BigDecimal.html)
* [math/big Float](http://golang.org/pkg/math/big/#Float)
* [decimal.Decimal](https://docs.python.org/3/library/decimal.html)

## Special values

| type                 | NaN | sNaN | qNaN | Infinity | +Infinity | -Infinity | 0 | -0 | +0 |
|----------------------|:---:|:----:|:----:|:--------:|:---------:|:---------:|:-:|:--:|:--:|
| java.math.BigDecimal |  -  |   -  |   -  |     -    |     -     |     -     | + |  - |  - |
| decimal.Decimal      |     |   +  |   +  |          |     +     |     +     |   |  + |  + |
| math/big Float       |  -  |   -  |   -  |          |     +     |     +     |   |  + |  + |
| decnumber            |  ?  |   +  |   +  |     ?    |     +     |     +     | ? |  + |  + |