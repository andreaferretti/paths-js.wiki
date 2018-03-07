Low level API
-------------

At the heart of the library there is a very simple API to compose SVG paths by method chaining. At this level, we do not try to abstract away the specification of SVG paths, and the parameters mimic exactly the ones in the specification. An empty path object is created with the function `Path()` and complex path objects can be obtained from the empty one by chaining path methods. Thus, one can produce a path like:

```js
var Path = require('paths/path');
var path = Path()
  .moveto(10, 20)
  .lineto(30, 50)
  .lineto(25, 28)
  .qcurveto(27, 30, 32, 27)
  .closepath();
```

Other than methods to compose other paths, path objects have the methods `print` and `points`. The `print` method will give the textual representation of the path, that can be used inside an SVG figure like:

```html
<!-- inside a template -->
<svg width=300 height=300>
  <path d="{{ path.print() }}" fill="blue" />
</svg>
```

The `points` method returns the array of points through which the path passes. This case be useful, for instance, to place labels near the endpoints.

The `instructions` method returns the array of instructions to build the path. This is used to access programmatically the single instructions and to join paths.

The `connect` method, applied to another path, adds the second path to the first one: if the end point of the first path is different from the start point of the second path, they are joined by a straight line.

All methods except `print` and `points` produce a new path (paths are immutable). These methods mimic the SVG path specification and are `moveto`, `lineto`, `hlineto`, `vlineto`, `curveto`, `qcurveto`, `smoothcurveto`, `smoothqcurveto` and `closepath`.

### Verbose API ###

It is also possible to use a more verbose API, where the parameters to the path methods are named. To do so, just pass an object to the path methods. The names of the parameters are the same as in the SVG specification. Hence:

```js
Path()
  .moveto(2, 10)
  .lineto(3, 5)
  .hlineto(4)
  .vlineto(3)
  .curveto(1, 1, 2, 5, 3, 1)
  .smoothcurveto(2, 5, 2, 6)
  .qcurveto(0, 1, 2, 3)
  .smoothqcurveto(6, -3)
  .arc(3, 3, 2, 0, 1, 6, -3)
  .closepath()
```

is equivalent to:

```js
Path()
  .moveto({x: 2, y: 10})
  .lineto({x: 3, y: 5})
  .hlineto({x: 4})
  .vlineto({y: 3})
  .curveto({x1: 1, y1: 1, x2: 2, y2: 5, x: 3, y:1})
  .smoothcurveto({x2: 2, y2: 5, x: 2, y: 6})
  .qcurveto({x1: 0, y1: 1, x: 2, y: 3})
  .smoothqcurveto({x: 6, y: -3})
  .arc({rx: 3, ry: 3, xrot: 2, largeArcFlag: 0, sweepFlag: 1, x: 6, y: -3})
  .closepath()
```

**NOTE**: `largeArcFlag` used to be `large_arc_flag` before 0.4. Similarly, `sweepFlag` used to be `sweep_flag`.

The verbose API can be freely mixed with the shorter one, so for instance:

```js
Path()
  .moveto(2, 10)
  .lineto(3, 5)
  .curveto({x1: 1, y1: 1, x2: 2, y2: 5, x: 3, y:1})
  .smoothcurveto(2, 5, 2, 6)
  .qcurveto({x1: 0, y1: 1, x: 2, y: 3})
```

is perfectly valid.

### Transforms  ###

In addition to the methods that mirror the SVG specification, the `Path()` object provides functions that transform the entire path. These functions can use either the short or verbose API. The available transforms are:

* `translate(dx, dy)`  
  Translates the `Path()` by x-dimension `dx` and y-dimension `dy`. Both dimensions default to zero.
* `rotate(angle, rx, ry)`  
  Rotates the `Path()` about the point `[rx, ry]` by `angle`. If `rx` and `ry` are not supplied, it will rotate the path about `[0, 0]`. Angle dimensions are expected in degrees.
* `scale(sx, sy)`  
  Scales the `Path()` in x- and y- dimension by `sx` and `sy`. If only `sx` is supplied, the `Path()` will scale uniformly in the x- and y- dimensions.
* `shearX(angle)`  
  Performs a shear transformation in the x-dimension by `angle`. Angle dimensions are expected in degrees.
* `shearY(angle)`   
  Performs a shear transformation in the y-dimension by `angle`. Angle dimensions are expected in degrees.

All transform functions can be chained in the same way as the previous functions, so if we have a `Path()`...

```js
var path = Path()
  .moveto(0, 0)
  .lineto(0, 1)
  .curveto(1, 1, 2, 5, 3, 1)
  .arc(1, 1, 0, 0, 1, 1, 0)
  .closepath()
```

...the path could be transformed by any of these functions in order:

```js
var transformedPath = path
  .translate(0, 2)
  .rotate(30, 4, 2)
  .scale(2, 3)
  .shearX(15)
  .shearY(-30)
```