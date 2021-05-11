# [nes::task_builder](task_builder)::execute

## Functions

```cpp
    template<typename Func, typename... Args>
(1) void execute(Func&& func, Args&&... args);
```

1. Pushes a task in the task list, without returning a [`nes::task_result`](task_result) (it saves a promise allocation). The return value of the function, if any, will be discarded. The function will be called as-if by calling `std::invoke(func, args...);`. The arguments to the thread function are moved or copied by value, if a reference argument needs to be passed to the thread function, it has to be wrapped using [std::\[c\]ref](https://en.cppreference.com/w/cpp/utility/functional/ref), or any other wrapper. 

## Parameters

Name | Description
-----|-------------
`func` | The function to be executed.
`args` | The arguments to be passed to `func`.

## Return value

None.

## Preconditions

1. `func` must be movable, and `std::invoke(func, args...);` must be well-formed.

## Exceptions

May throw a `std::bad_alloc`.
