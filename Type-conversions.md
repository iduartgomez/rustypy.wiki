## Calling Python from Rust

You can use the provided type definitions in `rustypy.rswrapper` submodule to compose compounded types. This are the primitive types conversions:

Python      |  Rust       |    Type Hint in Python
------------|-------------|--------------------------
int         |  c_long     |  int
float       |  c_double   |  float, rustypy.rswrapper.Double
string      |  String     |  str
bool        |  bool       |  bool

Container types supported:

Python      |  Rust       |    Type Hint in Python
------------|-------------|--------------------------
list        |  Vec        |  rustypy.rswrapper.List
dict        |  HashMap    |  rustypy.rswrapper.Dict
tuple       |  tuple      |  rustypy.rswrapper.Tuple

Any other type will be extracted as a PyObject and left to the client to
manage. You can leverage this to use generics.

A couple examples of complex types in Python:
```
import typing
from rustypy.rswrapper import Dict

@rust_bind
def dict(dict_arg: Dict[str, int]) -> Dict[str, int]:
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

use rustypy::{PyTuple, PyString, PyBool, PyDict, PyArg};
```
Return types in Python from Rust:

Python      |  Rust                             |  Type Hint in Python
------------|-----------------------------------|--------------------------------------
int         |  i64, i32, i16, i8, u32, u16, u8  |  int
int         |  u64                              |  rustypy.rswrapper.UnsignedLongLong  
float       |  f64                              |  float, rustypy.rswarpper.Double
float       |  f32                              |  rustypy.rswrapper.Float
string      |  PyString                         |  str
bool        |  PyBool                           |  bool

float defaults to double precision, but you can use normal float types too if you specify it in Python:
```
from rustypy.rswrapper import Double, Float

bindings.my_binded_func.restype = Float
bindings.my_binded_func.restype = Double
```
Ints default to i64 when returned from Rust but you can use any type supported by [PyArg](https://iduartgomez.github.io/rustypy/doc/rustypy/pytypes/enum.PyArg.html) (smaller integers will be casted as i64). (u64 will be added in the future)

Container types supported:

Python      |  Rust       |    Type Hint in Python
------------|-------------|--------------------------
list        |  PyList     |  rustypy.rswrapper.List
dict        |  PyDict     |  rustypy.rswrapper.Dict
tuple       |  PyTuple    |  rustypy.rswrapper.Tuple

PyDict keys have several bounds (need to implement Hash and Eq traits), the supported types as PyDict keys by rustypy can be found in the Rust crate [documentation](https://iduartgomez.github.io/rustypy/doc/rustypy/pytypes/pydict/enum.PyDictK.html).

Container and map types can contain other supported containers/maps. Examples on how to use them on Rust (unpacking incoming containers from Python) can be found either on the [Rust docs](https://iduartgomez.github.io/rustypy/doc/rustypy/index.html) or in the library tests.

For convenience container/map types can be converted to native Rust types using the corresponding macros:
- [unpack_pylist!](https://iduartgomez.github.io/rustypy/doc/rustypy/macro.unpack_pylist!.html)
- [unpack_pytuple!](https://iduartgomez.github.io/rustypy/doc/rustypy/macro.unpack_pytuple!.html)
- [unpack_pydict!](https://iduartgomez.github.io/rustypy/doc/rustypy/macro.unpack_pydict!.html)