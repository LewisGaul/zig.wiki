# Maths APIs in `std.math`

| Function  | Meaning      | Inputs     | Output      | Generic  | Notes           |
|-----------|--------------|------------|-------------|----------|-----------------|
| `exp`     | `e^x`        | `x: f<N>`  | @TypeOf(x)  |  No      |                 |
| `exp2`    | `2^x`        | `x: f<N>`  | @TypeOf(x)  |  No      |                 |
| `expm1`   | `e^x - 1`    | `x: f<N>`  | @TypeOf(x)  |  No      |                 |
| `expo2`   | `e^x / 2`    | `x: f<N>`  | @TypeOf(x)  |  No      |                 |
| `ln`      | `ln(x)`      | `x: f<N>`  | @TypeOf(x)  |  No      |                 |
| `log2`    | `log_2(x)`   | `x: f<N>`  | @TypeOf(x)  |  No      |                 |
| `log10`   | `log_10(x)`  | `x: f<N>`  | @TypeOf(x)  |  No      |                 |
| `log`     | `log_b(x)`   | `T: type, base: T, x: T`| T|  ish   | Odd that base must be of type `T`? |