# Rectangle and Square Calculator

[![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)

A small Python OOP project that models rectangles and squares. It calculates area, perimeter, and diagonal, draws shapes with `*`, and checks how many smaller shapes fit inside a larger one.

## Features

- Create `Rectangle(width, height)` and `Square(side)` objects
- Calculate area, perimeter, and diagonal
- Update dimensions with `set_width()`, `set_height()`, and `set_side()`
- Draw a shape with `get_picture()`
- Count how many shapes fit inside another with `get_amount_inside()`
- Print a readable object summary with `__str__()`

## Concepts practiced

`Classes & Objects` · `Inheritance` · `Method Overriding` · `Math` · `String Formatting` · `Loops`

## Project structure

| Class / Method | Description |
|----------------|-------------|
| `Rectangle` | Stores a width and height |
| `Square(Rectangle)` | Inherits from `Rectangle` and keeps both dimensions equal |
| `set_width()` / `set_height()` | Update rectangle dimensions; on a square, both sides change together |
| `set_side()` | Update a square's side length |
| `get_area()` | Calculate width × height |
| `get_perimeter()` | Calculate 2 × (width + height) |
| `get_diagonal()` | Calculate the diagonal with the Pythagorean theorem |
| `get_picture()` | Return an ASCII drawing made from `*` characters |
| `get_amount_inside(shape)` | Count whole shapes that fit using floor division |
| `__str__()` | Return a readable description of the object |

## Usage

Requires Python 3.8 or newer. Run `python` from the project directory, then try:

```pycon
>>> from polygon_calculator import Rectangle, Square
>>> rectangle = Rectangle(8, 5)
>>> square = Square(2)
>>> rectangle.get_area()
40
>>> rectangle.get_perimeter()
26
>>> rectangle.get_diagonal()
9.433981132056603
>>> print(rectangle.get_picture())
********
********
********
********
********
>>> rectangle.get_amount_inside(square)
8
>>> print(rectangle)
Rectangle(width=8, height=5)
>>> print(square)
Square(side=2)
```

Use positive numeric dimensions. `get_picture()` and `get_amount_inside()` expect whole-number dimensions because they use loops and floor division.

## Learning outcome

- Using inheritance and method overriding in Python
- Structuring programs around classes
- Applying geometry formulas in code
- Formatting text output and drawing simple ASCII shapes

## Future improvements

- [ ] Validate positive, finite dimensions
- [ ] Add unit tests with `pytest`
- [ ] Add a CLI that accepts dimensions from the user
- [ ] Add `Circle` and `Triangle` classes if the project expands beyond rectangles and squares
