## Calling Python from Rust

You can use the **typing** Python module to compose complex types from primitive
types. This are the primitive types conversions:

Python      |     Rust
------------|-------------
int         |  c_long
float       |  c_double
string      |  String
bool        |  bool

Container types supported:

Python      |     Rust
------------|-------------
list        |  Vec
dict        |  HashMap
tuple       |  tuple

Any other type will be extracted as a PyObject and left to the client to
manage. You can leverage this to use generics.

A couple examples of complex types in Python:
```
import typing

@rust_bind
def dict(dict_arg: typing.Dict[str, int]) -> typing.Dict[str, int]:
    """
    Use in Rust:
      dict.insert(String::from("first_key"), 1);
      let answ = python_modules.dict(dict);"""

    for k, v in dict_arg.items():
        dict_arg[k] = v + 1
    return dict_arg

T = typing.TypeVar('A', int, str)

@rust_bind
def generic(g_arg: T) -> T:
    """
    Use in Rust:
        let arg: PyLong = 0.to_py_object(py);
    	let answ = basics.generic1(arg.into_object());
    	assert_eq!(0, answ.extract::<c_long>(py).unwrap());"""

    assert isinstance(g_arg, int) or isinstance(g_arg, str), \
        'provided argument is not an int or str'
    return g_arg
```

Remember that the official CPython implementation does not have static type
checking, but the type annotations are used to infer the equivalent
types returned in Rust.

## Calling Rust from Python

In order to facilitate working between Rust and Python there are a few data types and macros you can use that will ease conversions and handling in Rust and Python. You can call them into scope the following way:
```
#[macro_use]
extern crate rustypy;

use rustypy::{PyTuple, PyString, PyBool, PyArg};
```
Return types in Python from Rust:

Python      |     Rust
------------|-------------
int         |  i64
float       |  f64
string      |  PyString
bool        |  PyBool

float defaults to double precision, but you can use normal float types too if you specify it in Python:
```
from rustypy.rswrapper import Double, Float

bindings.my_binded_func.restype = Float
bindings.my_binded_func.restype = Double
```

Container types supported:

Python      |     Rust
------------|-------------
tuple       |  PyTuple
list        |  PyList

Both tuples and lists can contain other supported containers. Examples on how to use them on Rust (unpacking incoming containers from Python) can be found either on the [Rust docs](https://iduartgomez.github.io/rustypy/doc/rustypy/index.html) or in the library tests.

PyTuples and PyList can be converted to native tuple and vec types using the corresponding macros:
- [unpack_pylist!](https://iduartgomez.github.io/rustypy/doc/rustypy/macro.unpack_pylist!.html)
- [unpack_pytuple!](https://iduartgomez.github.io/rustypy/doc/rustypy/macro.unpack_pytuple!.html)
