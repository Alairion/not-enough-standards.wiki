# [nes::timed_named_mutex](https://github.com/Alairion/not-enough-standards/wiki/timed_named_mutex)::~timed_named_mutex

## Functions

```cpp
(1) ~timed_named_mutex();
```

1. Destroys the named mutex object.

This function does not unlocks the mutex.

## Parameters

None.

## Exceptions

1. Does not throw.

## Implementation details

1. On Windows, calls `CloseHandle`  
On Posix systems, unmaps (`munmap`) and closes (`close`) the shared memory where the mutex belong
