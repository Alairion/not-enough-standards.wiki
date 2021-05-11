# [nes::task_builder](task_builder)::build

## Functions

```cpp
(1) nes::task_list build();
```

1. Builds the [`nes::task_list`](task_list). An empty task list is valid. After this call the builder is empty.

## Parameters

None.

## Return value

1. Returns the built [`nes::task_list `](task_list).

## Exceptions

May throw a `std::bad_alloc`.