# [nes::process](https://github.com/Alairion/not-enough-standards/wiki/process)::joinable

## Functions

```cpp
(1) bool joinable() const noexcept;
```

1. Checks if the process if joinable, i.e. represents a valid process. A default-constructed process is not joinable.

## Parameters

None.

## Return value

1. Returns `true` if the process represents a valid process.

## Complexity

1. Constant.

## Exceptions

1. Does not throw.
