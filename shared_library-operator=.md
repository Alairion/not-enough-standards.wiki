# [nes::shared_library](https://github.com/Alairion/not-enough-standards/wiki/shared_library)::operator=

## Functions

```cpp
(1) shared_library& operator=(const shared_library&) = delete;
(2) shared_library& operator=(shared_library&& other) noexcept;
```

1. Deleted copy-assignment operator.
2. Move-assignment operator. Replace the content with those of `other`. After this call, `other` does no longer represents a valid binary.

## Parameters

Name | Description
-----|-------------
`other` | An instance of [`nes::shared_library`](https://github.com/Alairion/not-enough-standards/wiki/shared_library)

## Return value

1. Deleted
2. `*this`

## Exceptions

1. Deleted.
2. Does not throw.
