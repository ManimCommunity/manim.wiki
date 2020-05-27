When submitting a new class through a PR, or any changes in general, there should be documentation where possible. Here are the guidelines for writing it.

# Numpy format

Use the numpy format for sections and formatting - see [https://numpydoc.readthedocs.io/en/latest/format.html](https://numpydoc.readthedocs.io/en/latest/format.html).

This includes:

1. The use of `Attributes` to specify ALL ATTRIBUTES (!!!) that a class can have, their respective types and a brief (or long, if needed) description. (See more on types on the next section.)

Also, `__init__` parameters should be specified as `Parameters` on the class docstring. Note that this can be omitted if the parameters and the attributes are the exact same (i.e., dataclass) - priority should be given to the `Attributes` section, in this case, which must **always be present**. (See more on Parameters in number 2 of this list.)

Example:

```py
class MyClass:
    """My cool class. Long or short (whatever is more appropriate) description here.
    Parameters
    ----------
    name : :class:`str`
        The user's name.
    id : :class:`int`
        The user's id.
    mobj : :class:`~.Mobject`, optional
        The mobject linked to this instance. Defaults to `Mobject()`.

    """
``` 

# Types