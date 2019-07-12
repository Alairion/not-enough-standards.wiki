# [nes::timed_semaphore](https://github.com/Alairion/not-enough-standards/wiki/timed_semaphore)::~timed_semaphore

## Functions

```cpp
(1) ~timed_semaphore();
```

1. Destroys the timed semaphore object.

## Exceptions

1. Does not throw.

## Implementation details

1. On Windows, the timed_semaphore is destroyed using `CloseHandle`  
On Posix systems, the timed_semaphore is destroyed using `sem_destroy`
