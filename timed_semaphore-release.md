# [nes::timed_semaphore](https://github.com/Alairion/not-enough-standards/wiki/timed_semaphore)::release

## Functions

```cpp
(1) void release();
```

1. Increments the resource counter.

## Parameters

None.

## Return value

1. None.

## Exceptions

1. May throw an exception if the resource counter can not be incremented.

## Implementation details

1. On Windows, calls `ReleaseSemaphore`  
On Posix systems, calls `sem_post`
