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
      let answ = python_modules.dict(py, dict);"""

    for k, v in dict_arg.items():
        dict_arg[k] = v + 1
    return dict_arg

T = typing.TypeVar('A', int, str)

@rust_bind
def generic(g_arg: T) -> T:
    """
    Use in Rust:
        let arg: PyLong = 0.to_py_object(py);
    	let answ = basics.generic1(py, arg.into_object());
    	assert_eq!(0, answ.extract::<c_long>(py).unwrap());"""

    assert isinstance(g_arg, int) or isinstance(g_arg, str), \
        'provided argument is not an int or str'
    return g_arg
```

Remember that the official CPython implementation does not have static type
checking, but the type annotations are used to infer the equivalent
types returned in Rust.
