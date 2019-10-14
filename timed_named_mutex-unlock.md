# [nes::timed_named_mutex](https://github.com/Alairion/not-enough-standards/wiki/timed_named_mutex)::unlock

## Functions

```cpp
(1) void unlock();
```

1. Unlocks the mutex.

## Parameters

None.

## Return value

1. None.

## Preconditions

1. The calling thread must own the mutex.

## Exceptions

1. Throw a `std::runtime_error` if the unlock operation fails.

## Implementation details

1. On Windows, calls `ReleaseMutex`  
On Posix systems, calls `pthread_mutex_unlock`
