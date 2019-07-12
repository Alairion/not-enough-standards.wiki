# [nes::semaphore](https://github.com/Alairion/not-enough-standards/wiki/semaphore)::~semaphore

## Functions

```cpp
(1) ~semaphore();
```

1. Destroys the semaphore object.

## Exceptions

1. Does not throw.

## Implementation details

1. On Windows, the semaphore is destroyed using `CloseHandle`  
On Posix systems, the semaphore is destroyed using `sem_destroy`
