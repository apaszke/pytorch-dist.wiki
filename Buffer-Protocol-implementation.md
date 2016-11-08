# Python 2.7.12

- [struct PyBufferProcs (line 295)]
- [Source code]

[Source code]: https://www.python.org/downloads/release/python-2712/
[struct PyBufferProcs (line 295)]: https://fossies.org/dox/Python-2.7.12/object_8h_source.html

# Resources

- [PEP 3118 -- Revising the buffer protocol]
- [An Introduction to the Python Buffer Protocol]
- https://github.com/python/cpython/blob/2.7/Include/object.h
- [PyObject_CheckBuffer(obj) in abstract.h]
- [PyBufferProcs in Python 2.7.12]
- [Format characters]

[Format characters]: https://docs.python.org/3/library/struct.html#format-characters
[PyObject_CheckBuffer(obj) in abstract.h]: https://hg.python.org/cpython/file/ee879c0ffa11/Include/abstract.h#l534
[An Introduction to the Python Buffer Protocol]: https://jakevdp.github.io/blog/2014/05/05/introduction-to-the-python-buffer-protocol/
[PEP 3118 -- Revising the buffer protocol]: https://www.python.org/dev/peps/pep-3118/
[PyBufferProcs in Python 2.7.12]: https://docs.python.org/2/c-api/typeobj.html#c.PyBufferProcs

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

## Python 3.4.2

```
[('__class__', memoryview),
 ('__delattr__',
  <method-wrapper '__delattr__' of memoryview object at 0x7ff32a7a8c00>),
 ('__delitem__',
  <method-wrapper '__delitem__' of memoryview object at 0x7ff32a7a8c00>),
 ('__dir__', <function memoryview.__dir__>),
 ('__doc__',
  'memoryview(object)\n\nCreate a new memoryview object which references the given object.'),
 ('__enter__', <function memoryview.__enter__>),
 ('__eq__', <method-wrapper '__eq__' of memoryview object at 0x7ff32a7a8c00>),
 ('__exit__', <function memoryview.__exit__>),
 ('__format__', <function memoryview.__format__>),
 ('__ge__', <method-wrapper '__ge__' of memoryview object at 0x7ff32a7a8c00>),
 ('__getattribute__',
  <method-wrapper '__getattribute__' of memoryview object at 0x7ff32a7a8c00>),
 ('__getitem__',
  <method-wrapper '__getitem__' of memoryview object at 0x7ff32a7a8c00>),
 ('__gt__', <method-wrapper '__gt__' of memoryview object at 0x7ff32a7a8c00>),
 ('__hash__',
  <method-wrapper '__hash__' of memoryview object at 0x7ff32a7a8c00>),
 ('__init__',
  <method-wrapper '__init__' of memoryview object at 0x7ff32a7a8c00>),
 ('__le__', <method-wrapper '__le__' of memoryview object at 0x7ff32a7a8c00>),
 ('__len__',
  <method-wrapper '__len__' of memoryview object at 0x7ff32a7a8c00>),
 ('__lt__', <method-wrapper '__lt__' of memoryview object at 0x7ff32a7a8c00>),
 ('__ne__', <method-wrapper '__ne__' of memoryview object at 0x7ff32a7a8c00>),
 ('__new__', <function memoryview.__new__>),
 ('__reduce__', <function memoryview.__reduce__>),
 ('__reduce_ex__', <function memoryview.__reduce_ex__>),
 ('__repr__',
  <method-wrapper '__repr__' of memoryview object at 0x7ff32a7a8c00>),
 ('__setattr__',
  <method-wrapper '__setattr__' of memoryview object at 0x7ff32a7a8c00>),
 ('__setitem__',
  <method-wrapper '__setitem__' of memoryview object at 0x7ff32a7a8c00>),
 ('__sizeof__', <function memoryview.__sizeof__>),
 ('__str__',
  <method-wrapper '__str__' of memoryview object at 0x7ff32a7a8c00>),
 ('__subclasshook__', <function memoryview.__subclasshook__>),
 ('c_contiguous', True),
 ('cast', <function memoryview.cast>),
 ('contiguous', True),
 ('f_contiguous', True),
 ('format', 'f'),
 ('itemsize', 4),
 ('nbytes', 40),
 ('ndim', 1),
 ('obj',  3.390814940344791e-38
   0.0
   1.4416962174931444e-38
   0.0
   1.4921108792975701e-10
   4.5899531198959383e-41
   2.1325389371051884e-13
   4.5899531198959383e-41
   6.726232628759122e-44
   0.0
  [torch.FloatStorage of size 10]),
 ('readonly', False),
 ('release', <function memoryview.release>),
 ('shape', (40,)),
 ('strides', (4,)),
 ('suboffsets', ()),
 ('tobytes', <function memoryview.tobytes>),
 ('tolist', <function memoryview.tolist>)]
```