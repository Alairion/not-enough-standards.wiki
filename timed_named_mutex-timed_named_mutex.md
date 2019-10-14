# [nes::timed_named_mutex](https://github.com/Alairion/not-enough-standards/wiki/timed_named_mutex)::timed_named_mutex

## Functions

```cpp
(1) explicit timed_named_mutex(const std::string& name);
(2) timed_named_mutex(const timed_named_mutex&) = delete;
(3) timed_named_mutex(timed_named_mutex&&) = delete;
```

1. Create a new, or open an existing, named mutex object. 
2. Deleted copy-constructor.
3. Deleted move-constructor.

## Parameters

Name | Description
-----|-------------
`name` | The UTF-8 encoded name of the named mutex object. The real name of the named mutex object is `named_mutex_root + name`

## Preconditions

`name` must not be empty.

## Complexity

1. Explicit.
2. Deleted.
3. Deleted.

## Exceptions

1. Throws a `std::runtime_error` if the named mutex object can not be created or opened.
2. Deleted.
3. Deleted.

## Implementation details

1. On Windows, first tries to create a new named mutex using `CreateMutexW`, and if it already exists opens it with `OpenMutexW`  
On Posix systems, allocates a shared memory object (`shm_open` + `ftruncate`) with the specified name (`named_mutex_root + name`), then construct a process-shared and robust (`PTHREAD_PROCESS_SHARED`, `PTHREAD_MUTEX_ROBUST`) mutex inside the shared memory segment, if not already initialized
