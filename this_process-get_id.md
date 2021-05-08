# [nes::this_process](this_process)::get_id

## Functions

```cpp
(1) process::id get_id() noexcept;
```

1. Returns the current process's id.

## Parameters

None.

## Return value

1. Returns a [`nes::process::id`](process-id) that is the unique identifier for the current process.

## Exceptions

1. Does not throw.

## Implementation details

1. On Windows, returns `process::id{GetCurrentProcessId()}`  
On Posix systems, returns `process::id{getpid()}`
