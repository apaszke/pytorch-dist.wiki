# Python 2.7.12

- [struct PyBufferProcs (line 295)]
- [Source code]

[Source code]: https://www.python.org/downloads/release/python-2712/
[struct PyBufferProcs (line 295)]: https://fossies.org/dox/Python-2.7.12/object_8h_source.html

# Output of `inspect.getmembers(memoryview(torch.IntStorage(10)))`

## Python 2.7.12

```
[('__class__', memoryview),
 ('__delattr__',
  <method-wrapper '__delattr__' of memoryview object at 0x102901938>),
 ('__delitem__',
  <method-wrapper '__delitem__' of memoryview object at 0x102901938>),
 ('__doc__',
  'memoryview(object)\n\nCreate a new memoryview object which references the given object.'),
 ('__eq__', <method-wrapper '__eq__' of memoryview object at 0x102901938>),
 ('__format__', <function __format__>),
 ('__ge__', <method-wrapper '__ge__' of memoryview object at 0x102901938>),
 ('__getattribute__',
  <method-wrapper '__getattribute__' of memoryview object at 0x102901938>),
 ('__getitem__',
  <method-wrapper '__getitem__' of memoryview object at 0x102901938>),
 ('__gt__', <method-wrapper '__gt__' of memoryview object at 0x102901938>),
 ('__hash__', <method-wrapper '__hash__' of memoryview object at 0x102901938>),
 ('__init__', <method-wrapper '__init__' of memoryview object at 0x102901938>),
 ('__le__', <method-wrapper '__le__' of memoryview object at 0x102901938>),
 ('__len__', <method-wrapper '__len__' of memoryview object at 0x102901938>),
 ('__lt__', <method-wrapper '__lt__' of memoryview object at 0x102901938>),
 ('__ne__', <method-wrapper '__ne__' of memoryview object at 0x102901938>),
 ('__new__', <function __new__>),
 ('__reduce__', <function __reduce__>),
 ('__reduce_ex__', <function __reduce_ex__>),
 ('__repr__', <method-wrapper '__repr__' of memoryview object at 0x102901938>),
 ('__setattr__',
  <method-wrapper '__setattr__' of memoryview object at 0x102901938>),
 ('__setitem__',
  <method-wrapper '__setitem__' of memoryview object at 0x102901938>),
 ('__sizeof__', <function __sizeof__>),
 ('__str__', <method-wrapper '__str__' of memoryview object at 0x102901938>),
 ('__subclasshook__', <function __subclasshook__>),
 ('format', 'i'),
 ('itemsize', 4L),
 ('ndim', 1L),
 ('readonly', False),
 ('shape', (10L,)),
 ('strides', (4L,)),
 ('suboffsets', None),
 ('tobytes', <function tobytes>),
 ('tolist', <function tolist>)]
```