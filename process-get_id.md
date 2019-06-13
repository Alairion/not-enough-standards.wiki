# [nes::process](https://github.com/Alairion/not-enough-standards/wiki/process)::get_id

## Functions

```cpp
(1) id get_id() const noexcept;
```

1. Returns the unique identifier for the process. 

## Parameters

None.

## Return value

1. Returns the unique identifier for the process. If the process object does not represent a valid process, returns `process::id{}`.

## Complexity

1. Constant.

## Exceptions

1. Does not throw.
