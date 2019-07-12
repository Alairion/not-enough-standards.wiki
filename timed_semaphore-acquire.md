# [nes::timed_semaphore](https://github.com/Alairion/not-enough-standards/wiki/timed_semaphore)::acquire

## Functions

```cpp
(1) void acquire();
```

1. Wait until a resource is available, then decrements the resource counter.

## Parameters

None.

## Return value

1. None.

## Exceptions

1. May throw an exception is the resource counter can not be decremented.

## Implementation details

1. On Windows, calls `WaitForSingleObject`  
On Posix systems, calls `sem_wait`

