# [nes::named_mutex](https://github.com/Alairion/not-enough-standards/wiki/named_mutex)::~named_mutex

## Functions

```cpp
(1) ~named_mutex();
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
