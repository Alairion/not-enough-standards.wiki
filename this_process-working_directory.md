# [nes::this_process](https://github.com/Alairion/not-enough-standards/wiki/this_process)::working_directory

## Functions

```cpp
(1) std::string working_directory();
```

1. Returns the current process's working directory.

## Parameters

None.

## Return value

1. Returns UTF-8 encoded [`std::string`](https://en.cppreference.com/w/cpp/string/basic_string) that is the absolute path of current process's working directory.

## Exceptions

1. May throw any exception thrown by [`std::string`](https://en.cppreference.com/w/cpp/string/basic_string).

## Implementation details

1. On Windows, calls `GetCurrentDirectoryW`  
On Posix systems, calls `getcwd`.
