# [nes::process](https://github.com/Alairion/not-enough-standards/wiki/process)::~process

## Functions

```cpp
(1) ~process();
```

1. Destroy the process object. If `joinable()` returns `true`, calls `std::terminate`.

## Parameters

1. None.

## Preconditions

1. `joinable()` returns `false`.

## Exceptions

1. Does not throw.

## Implementation details

1. This function check if the process is not joinable. If it is, calls `std::terminate`.
