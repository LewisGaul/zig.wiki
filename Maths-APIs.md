## Table of functions in `std.math`

| Function  | Meaning      | Inputs     | Output        | Generic  | Notes           |
|-----------|--------------|------------|---------------|----------|-----------------|
| `negate`  | `-x`         | `x: T`     | `!T`          | Yes      | Uses `sub()`    |
| `add`     | `x + y`      | `T: type, x: T, y: T`| `!T`| Yes      | Uses `@addWithOverflow()` |
| `sub`     | `x - y`      | `T: type, x: T, y: T`| `!T`| Yes      | Uses `@subWithOverflow()` |
| `mul`     | `x * y`      | `T: type, x: T, y: T`| `!T`| Yes      | Uses `@mulWithOverflow()` |
| `divTrunc`| `x / y`      | `T: type, x: T, y: T`| `!T`| Yes      | Uses `@divTrunc()` |
| `divFloor`| `x / y`      | `T: type, x: T, y: T`| `!T`| Yes      | Uses `@divFloor()` |
| `divCeil` | `x / y`      | `T: type, x: T, y: T`| `!T`| Yes      | Uses `@ceil(x/y)` |
| `divExact`| `x / y`      | `T: type, x: T, y: T`| `!T`| Yes      | Uses `@divTrunc()` |
| `mod`     | `x % y`      | `T: type, x: T, y: T`| `!T`| Yes      | Uses `@mod()`   |
| `rem`     |              | `T: type, x: T, y: T`| `!T`| Yes      | Uses `@rem()`, may be negative |
| `shl`     | `x << y`     | `T: Int, x: T, y: U` | `T` | Yes      |                 |
| `shlExact`| `x << y`     | `T: Int, x: T, y: U` | `!T`| Yes      |                 |
| `shr`     | `x >> y`     | `T: Int, x: T, y: U` | `T` | Yes      |                 |
| `rotl`    |              | `T: Uint, x: T, y: U`| `T` | Yes      | Rotate bits left |
| `rotr`    |              | `T: Uint, x: T, y: U`| `T` | Yes      | Rotate bits right |
| `min`     | `min(x, y)`  | `x: T, y: U`| `Min(T, U)`  | Yes      |                 |
| `max`     | `max(x, y)`  | `x: T, y: U`| `Max(T, U)`  | Yes      |                 |
| `min3`    | `min(x, y, z)`| `x: T, y: T, z: T`| `T`   | Yes      |                 |
| `max3`    | `max(x, y, z)`| `x: T, y: T, z: T`| `T`   | Yes      |                 |
| `maxInt`  |              | `T: Int`   | `comptime_int`| Yes      | Change name to `intMax()`? |
| `minInt`  |              | `T: Int`   | `comptime_int`| Yes      | Change name to `intMin()`? |
| `floatMax`|              | `T: Float` |               | Missing  | Add this?       |
| `floatMin`|              | `T: Float` |               | Missing  | Add this?       |
| `floatTrueMin`|          | `T: Float` |               | Missing  | Add this?       |
| `floatEps`|              | `T: Float` |               | Missing  | Add this?       |
| `floatToint`|            | `T: Float` |               | Missing  | Add this?       |
| `floatMantissaBits`|     | `T: Float` |               | No       |                 |
| `floatExponentBits`|     | `T: Float` |               | No       |                 |
| `inf`     | `N`-bit `inf`| `T: Float` | `T`           | No - fix |                 |
| `nan`     | `N`-bit `nan`| `T: Float` | `T`           | No - fix | Returns quiet NaN (?) |
| `snan`    | `N`-bit `snan`| `T: Float`| `T`           | No - fix | Signalling NaN  |
| `signbit` | `sign(x)`    | `x: f<N>`  | `bool`        | No - fix | `true` => -ve   |
| `fabs`    | `\|x\|`        | `x: f<N>`  | `T`           | No - fix |                 |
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
| `frexp`   | inv `ldexp`  | `x: f<N>`  | `frac: T, exp: i32`| No - fix?|            |
| `modf`    | `x mod 1`    | `x: f<N>`  | `frac: T, int: T`| No    |                 |
| `exp`     | `e^x`        | `x: f<N>`  | `T`           | No       |                 |
| `exp2`    | `2^x`        | `x: f<N>`  | `T`           | No       |                 |
| `expm1`   | `e^x - 1`    | `x: f<N>`  | `T`           | No       | Minimising rounding error |
| `expo2`   | `e^x / 2`    | `x: f<N>`  | `T`           | No       | Minimising rounding error |
| `pow`     | `x^y`        | `T: type, x: T, y: T`| `T` | ish      |                 |
| `powi`    | `p^q`        | `T: Int, x: T, y: T`| `T`  | Yes      | Integer implementation of `pow()` |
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


## NaN handling

In the regaular mathematical domain/range these functions behave as expected, e.g. simple cases like `exp(0) -> 1`. Infinity (positive or negative) is also a valid float, useful for things like `log(0) -> -inf`. To avoid these functions having to return error types, there is also a 'NaN' float ('Not a Number'), which is returned in cases the mathematical result is undefined, e.g. `log(-1) -> nan`. If an input is NaN then the output is also NaN.

NaNs are defined as any float with all exponent bits set, and the mantissa being nonzero (zero mantissa would be inf). The sign bit (highest bit) may or may not be set, but there isn't really considered to such a thing as a 'negative NaN'. Note that since the mantissa can be any nonzero value, there are *lots* of NaNs! They are generally all treated the same.

A quote from the C(17) standard:
> **Recommended practice**
>
> 13 If a function with one or more NaN arguments returns a NaN result, the result should be the same as one of the NaN arguments (after possible type conversion), except perhaps for the sign.

This suggests that the mantissa value of an input NaN (the NaN 'payload') should be unchanged in the output NaN. The sign bit may or may not be changed (e.g. `exp(-nan) -> nan`), presumably as required for optimisation.

The Zig implementations of maths functions are copied from Musl, so the behaviour with NaNs should also be copied from there. Both Musl and GCC *do not* change the sign bit on NaNs when passing into the `exp()` function, so `exp(-nan) -> -nan` for any mantissa payload (which is unchanged).

See section 6 "Infinity, NaNs, and sign bit" of IEEE-754 2008 for more details. There are some elements of Zig's NaN handling that should be tidied up, e.g. `std.math.nan()` currently returns a signalling NaN, and `std.math.snan()` returns the same thing (while there are qNaN constants, there is no `qnan()` function returning them).


## TODOs

- [X] Fill in all missing testcases
  - [X] `ln()` - sanity
  - [X] `log2()` - sanity
  - [X] `log10()` - sanity
  - [X] `log1p()` - sanity
  - [X] `expm1()` - sanity
  - [X] `ln()` - boundary
  - [X] `log2()` - boundary
  - [X] `log10()` - boundary
  - [X] `log1p()` - boundary
  - [X] `expm1()` - boundary
- [ ] Fix failing testcases
  - [X] `expm1_32()` for certain small negative inputs
  - [ ] `expm1_32()` flushing to inf too soon (bug inherited from upstream)
  - [X] `exp2_32()` flushing to 0 too soon
  - [X] `ln64()` for positive subnormal inputs
  - [ ] `math.e` accuracy error in `exp64(1)` (off in last bit, inherited from upstream)
  - [X] Various last-bit errors (check whether consistent with Musl even if not with GCC)
- [X] Share 'special' testcases between f32 and f64 (etc.)
- [ ] Add comments to sanity tests
- [ ] Tidy up Zig code, where it's been ported from C (Musl)
- [ ] Move checks like `if (math.isNaN(x)) return x;` into the body of implementations for performance reasons
- [ ] Compare with other implementations such as GCC (property-based testing finds some differences in the last digit)
- [ ] Fix `expo2()`
- [ ] Add missing `exp10()`
- [ ] Update implementations where Musl has moved to a newer method
  - [ ] `exp()` and/or `exp2()` (check)
- [ ] Work out what's going on with raising exceptions (e.g. `math.raiseOverflow()`)
- [ ] Support rounding modes??
