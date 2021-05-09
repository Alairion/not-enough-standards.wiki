# [nes::thread_pool](thread_pool)::wait_idle

## Functions

```cpp
(1) void wait_idle();
```

1. Blocks calling thread until all tasks submitted to the thread pool are done. This function may cause deadlocks if a fence needs to be signaled by the calling thread, or if one of the task can't end for any reason.

## Parameters

Name | Description
-----|-------------
`symbol` | The symbol name, i.e. the function name

## Return value

None.

## Exceptions

May throw an [`std::system_error`](https://en.cppreference.com/w/cpp/error/system_error)