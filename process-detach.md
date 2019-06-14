# [nes::process](https://github.com/Alairion/not-enough-standards/wiki/process)::detach

## Functions

```cpp
(1) void detach();
```

1. Permits the process to run independently from the process object. After a call to `detach`, the process object no longer represents a valid process.

**Note:** on Posix systems, if the parent process ends before the detached child, the child becomes an [orphan process](https://en.wikipedia.org/wiki/Orphan_process). If the parent process after before the detached child, the child becomes a [zombie process](https://en.wikipedia.org/wiki/Zombie_process) until the parent ends.

## Parameters

None.

## Return value

1. None.

## Preconditions

1. `joinable()` returns `true`.

## Postconditions

1. `joinable()` returns `false`.

## Exceptions

1. May throw a `std::runtime_error` if the process can not be detached.

## Implementation details

1. On Windows, closes the handles  
On Posix systems, just "forget" the child's id.