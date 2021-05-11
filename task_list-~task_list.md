# [nes::task_list](task_list)::~task_list

## Functions

```cpp
(1) ~task_list();
```

1. Destruct the task list. After the task list is destroyed, all [`nes::task_result`](task_result)s and [`nes::task_fence`](task_fence)s linked to this task list become invalid.

## Parameters

None.

## Exceptions

1. Does not throw.
