# [nes::shared_library](https://github.com/Alairion/not-enough-standards/wiki/shared_library)::~shared_library

## Functions

```cpp
(1) ~shared_library();
```

1. Destruct the shared library object. After the shared library has been destroyed, calling a function, returned by `load` from this instance, is undefined-behaviour.

## Parameters

1. None.

## Exceptions

1. Does not throw.

## Implementation details

1. On Windows, the library is freed using `FreeLibrary()`. If the shared library object represents the current binary this function does nothing.  
On Posix systems, the library is freed using `dlclose()`.
