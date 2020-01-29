###### Standard Trigonometry Functions
* `sin(x)` — Standard sine function.
* `sinh(x)` — Standard hyperbolic sine function.
* `cos(x)` — Standard cosine function.
* `cosh(x)` — Standard hyperbolic cosine function.
* `tan(x)` — Standard tangent function.
* `tanh(x)` — Standard hyperbolic tangent function.
* `acos(x)` — Standard arc cosine function.
* `acosh(x)` — Standard arc hyperbolic cosine function.
* `asin(x)` — Standard arc sine function.
* `asinh(x)` — Standard arc hyperbolic sine function.
* `atan(x)` — Standard arc tangent function.
* `atanh(x)` — Standard arc hyperbolic tangent function.

###### General Math Functions
* `abs(value) -> value` — evaluates the absolute value of the value given
* `sign(value) -> value` — evaluates to 1 if positive, -1 if negative, and 0 if 0
* `sqrt(x)` — Returns the square root of x.
* ~~`tween(number, number, percent)` — Calculates the number `percent` of the way from `number` two to `number` one.~~ **Removed:** look for `interpolate` in the FFL library `lib.math`, and/or look at our `easing` functions in `lib.math`.
* `wave(int) -> int` — a wave with a period of 1000 and height of 1000
* `max(args...) -> value` — evaluates to the maximum of the given arguments. If given a single argument list, will evaluate to the maximum of the member items.
* `median(args...) -> value` — evaluates to the median of the given arguments. If given a single argument list, will evaluate to the median of the member items.
* `min(args...) -> value` — evaluates to the minimum of the given arguments. If given a single argument list, will evaluate to the minimum of the member items.


###### Geometry Functions
* `rotate_rect(int center_x, int center_y, int rotation, int[8] rect) -> int[8]` — rotates rect and returns the result
* `angle(x1, y1, x2, y2) -> int` — Returns the angle, from 0°, made by the line described by the two points (x1, y1) and (x2, y2).
* `angle_delta(a, b) -> int` — Given two angles, returns the smallest rotation needed to make a equal to b.
* ~~`distance(u,v)` — Returns the distance between points u and v. u and v may be an x/y pair in a list, an object, or a map with keys midpoint_x and midpoint_y.~~  **Removed**:  Look for `length` in the `lib.math` FFL library.
* `orbit(x, y, angle, dist) -> [x,y]` — Returns the point as a list containing an x/y pair which is dist away from the point as defined by x and y passed in, at the angle passed in. Useful in conjunction with angle_to(obj, obj).
