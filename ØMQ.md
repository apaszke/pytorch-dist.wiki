# Installation

- ZMQ official C++ bindings: https://github.com/zeromq/cppzmq

## macOS

### Base installation

```sh
brew install --universal zeromq
```

### C++ bindings

```sh
git clone https://github.com/zeromq/cppzmq
cp cppzmq/zmq.hpp /usr/local/include/
cp cppzmq/zmq_addon.hpp /usr/local/include/
```

### Reference

- [_Getting Started with the ZeroMQ (ØMQ) C++ Bindings_ on macOS]

# Examples

https://github.com/booksbyus/zguide/tree/master/examples

## Build C++ examples

### macOS

1. Install 0MQ and C++ bindings (see instructions above).
2. Clone https://github.com/booksbyus/zguide.
3. Go to `examples/C++`.
4. Open `asyncsrv.cpp` and change `#include <zhelpers.hpp>` to `#include "zhelpers.hpp"`.
5. Run:

   ```sh
   INCDIR=/usr/local/include/ ./build all
   ```

   I get a lot of warnings like this:

   > ```
   > clang: warning: -lzmq: 'linker' input unused
   > clang: warning: argument unused during compilation: '-L/usr/local/Cellar/zeromq/4.1.6/lib'
   > ```

   but it doesn't seem to matter.

# Miscellaneous 

- [Tuning 0MQ to make it faster on your OS](http://zeromq.org/docs:tuning-zeromq)
- [0MQ v4.1-stable API]

## Alternatives

### nanomsg

It looks more promising than ZMQ to our project but [it is rather dead (link)](http://sealedabstract.com/rants/nanomsg-postmortem-and-other-stories/).

[0MQ v4.1-stable API]: http://api.zeromq.org/4-1:_start
[_Getting Started with the ZeroMQ (ØMQ) C++ Bindings_ on macOS]: http://davidraleigh.io/getting-started-with-zeromq-omq/