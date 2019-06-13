# [nes::process](https://github.com/Alairion/not-enough-standards/wiki/process)::return_code

## Functions

```cpp
(1) return_code_type return_code() const noexcept;
```

1. Returns the return code of the process. The return code is stored after a call to [`kill`](https://github.com/Alairion/not-enough-standards/wiki/process-kill) or [`join`](https://github.com/Alairion/not-enough-standards/wiki/process-join), so this function only returns a copy of it, and can be called multiple times.

## Parameters

None.

## Return value

1. Returns the return code of the process if [`kill`](https://github.com/Alairion/not-enough-standards/wiki/process-kill) or [`join`](https://github.com/Alairion/not-enough-standards/wiki/process-join) have been called, otherwise returns `return_code_type{}`.

## Complexity

1. Constant.

## Exceptions

1. Does not throw.
