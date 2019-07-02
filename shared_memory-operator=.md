# [nes::shared_memory](https://github.com/Alairion/not-enough-standards/wiki/shared_memory)::operator=

## Functions

```cpp
(1) shared_memory& operator=(const shared_memory&) = delete;
(2) shared_memory& operator=(shared_memory&& other) noexcept;
```

1. Deleted copy-assignment operator.
2. Move-assignment operator. Replace the content with those of other. After this call, other does no longer represents any shared memory object.

## Parameters

Name | Description
-----|-------------
`other` | An instance of [`nes::shared_memory`](https://github.com/Alairion/not-enough-standards/wiki/shared_memory)

## Return value

1. Deleted.
2. `*this`

## Exceptions

1. Deleted.
2. Does not throw.
