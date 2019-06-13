# [nes::shared_library](https://github.com/Alairion/not-enough-standards/wiki/shared_library)::native_handle

## Functions

```cpp
(1) native_handle_type native_handle() const noexcept;
```

1. Returns the underlying, implementation-defined, representation of a shared library.

## Parameters

None.

## Return value

1. Returns the underlying, implementation-defined, representation of a shared library. If the shared library was default-constructed or moved the returned value is a null handle.

## Complexity

1. Constant.

## Exceptions

1. Does not throw.
