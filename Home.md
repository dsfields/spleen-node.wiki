Welcome to the spleen-node wiki!

## Roadmap

* ~~__1.1.0__: support for the `nil` literal.~~

* ~~__1.2.0__: support for reordering statements given an ordered set of field targets.~~

* __1.3.0__: support for the `search` and `nsearch` operators, which allow for full-text index queries.

* __1.4.0__: support for geospatial queries:
  + _Literals_
    - Coordinate
    - Bounding Box (polygons and ellipses)
  + _Operators_
    - Compare whether or not a coordinate is within a bounding box.
    - Compare whether or not two bounding boxes intersect with one another.

* __1.5.0__: normalize() method that simplifies expressions, and standardizes the order of tuples in a `Clause`.

* __1.6.0__: support for arithmetic operators:
  + Add
  + Subtract
  + Multiply
  + Divide
  + Modulus

* __1.7.0__: support for a variety of functions:
  + _Math_
    - Absolute value
    - Arccosine
    - Hyperbolic arccosine
    - Arcsine
    - Hyperbolic arcsine
    - Arctangent
    - Hyperbolic arctangent
    - Arctangent of the quotient of two numbers
    - Cube root
    - Ceiling
    - Cosine
    - Hyperbolic cosine
    - Exponent of Euler's constant
    - Floor
    - Square root of the sum of squares
    - Natural logarithm
    - Base 10 logarithm
    - Base 2 logarithm
    - Max of two or more numbers
    - Min of two ore more numbers
    - Exponents
    - Pseudo-random number
    - Round
    - Sine
    - Hyperbolic sine
    - Square root
    - Tangent
    - Hyperbolic tangent
    - Truncate
  + _String_
    - Concat
    - Join
    - Substring
    - Reverse
    - Replace
    - Index of character
    - Last index of character
    - Char at index
    - Upper case
    - Lower case
    - Trim
    - Right trim
    - Left trim
    - Repeat
    - Ends with
    - Starts with
    - Pad left
    - Pad right
  + _Date/time_
    - Now
    - Add minutes
    - Add hours
    - Add days
    - Add weeks
    - Add years
    - Subtract minutes
    - Subtract hours
    - Subtract days
    - Subtract weeks
    - Subtract years
    - Year
    - Month
    - Day of week