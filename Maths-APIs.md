# Maths APIs in `std.math`

| Function  | Meaning      | Inputs     | Output        | Generic  | Notes           |
|-----------|--------------|------------|---------------|----------|-----------------|
| `ceil`    | `ceil(x)`    | `x: f<N>`  | `T`           | No       |                 |
| `floor`   | `floor(x)`   | `x: f<N>`  | `T`           | No       |                 |
| `trunc`   | `trunc(x)`   | `x: f<N>`  | `T`           | No       |                 |
| `round`   | `round(x)`   | `x: f<N>`  | `T`           | No       |                 |
| `sqrt`    | `x^(1/2)`    | `x: T`     | `Sqrt(T)`     | No?      | Uses `@sqrt()`  |
| `cbrt`    | `x^(1/3)`    | `x: f<N>`  | `T`           | No       |                 |
| `fma`     | `x * y + z`  | `T: type, x: T, y: T, z: T`| `T`| No  | Minimising rounding error |
| `hypot`   | `sqrt(x^2 + y^2)`| `T: type, x: T, y: T`| `T`| No    | Minimising rounding error |
| `ldexp`   | `x * 2^n`    | `x: T, n: i32`| `T`        | Yes      | See `scalbn()`  |
| `scalbn`  | `x * r^n`    | `x: T, n: i32`| `T`        | Yes      | Alias for `ldexp()` |
| `exp`     | `e^x`        | `x: f<N>`  | `T`           | No       |                 |
| `exp2`    | `2^x`        | `x: f<N>`  | `T`           | No       |                 |
| `expm1`   | `e^x - 1`    | `x: f<N>`  | `T`           | No       | Minimising rounding error |
| `expo2`   | `e^x / 2`    | `x: f<N>`  | `T`           | No       | Minimising rounding error |
| `pow`     | `x^y`        | `T: type, x: T, y: T`| `T` | ish      |                 |
| `powi`    | `p^q`        | `T: .Int, x: T, y: T`| `T` | Yes      | Integer implementation of `pow()` |
| `ln`      | `ln(x)`      | `x: f<N>`  | `T`           | No       |                 |
| `log2`    | `log_2(x)`   | `x: f<N>`  | `T`           | No       |                 |
| `log10`   | `log_10(x)`  | `x: f<N>`  | `T`           | No       |                 |
| `log1p`   | `ln(x + 1)`  | `x: f<N>`  | `T`           | No       | Minimising rounding error |
| `log`     | `log_b(x)`   | `T: type, base: T, x: T`| `T`| ish    | Odd that base must be of type `T`? |
| `ilogb`   | ?            | `x: f<N>`  | `i32`         | No - fix | Should be generic |
| `sin`     | `sin(x)`     | `x: f<N>`  | `T`           | No       |                 |
| `cos`     | `cos(x)`     | `x: f<N>`  | `T`           | No       |                 |
| `tan`     | `tan(x)`     | `x: f<N>`  | `T`           | No       |                 |
| `asin`    | `arcsin(x)`  | `x: f<N>`  | `T`           | No       |                 |
| `acos`    | `arccos(x)`  | `x: f<N>`  | `T`           | No       |                 |
| `atan`    | `arctan(x)`  | `x: f<N>`  | `T`           | No       |                 |
| `sinh`    | `sinh(x)`    | `x: f<N>`  | `T`           | No       |                 |
| `cosh`    | `cosh(x)`    | `x: f<N>`  | `T`           | No       |                 |
| `tanh`    | `tanh(x)`    | `x: f<N>`  | `T`           | No       |                 |
| `asinh`   | `arcsinh(x)` | `x: f<N>`  | `T`           | No       |                 |
| `acosh`   | `arccosh(x)` | `x: f<N>`  | `T`           | No       |                 |
| `atanh`   | `arctanh(x)` | `x: f<N>`  | `T`           | No       |                 |
