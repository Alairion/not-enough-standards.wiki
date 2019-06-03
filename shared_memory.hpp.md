# Shared Memory

Not Enough Standards' shared memory utilities are defined in header <nes/shared_memory.hpp>

## Description

Shared memory is a segment of memory that can be shared among multiple processes, using a literal identifier. Once mapped, a shared memory segment can be used as any type of memory, i.e. with pointers.  
Shared memory is the lowest level of inter-process communication: a read or write operation on a shared memory segment are the same as on a private memory segment, only the operating system is aware of the fact that this memory is shared between multiple processes.

As any type of memory, shared memory access must be synchronized if multiple process can read and write at the same time, in order to prevent memory corruptions.

On mapping or opening, you may ask the system to mark the mapped part as read-only segment for your process. It is a good practice if you don't need to write on this segment. A write operation on a read-only segment will be cancelled and your process will receive an access violation error (segmentation fault). This is useful to prevent from corruption of a memory segment that is not yours.

### [nes::shared_memory](https://github.com/Alairion/not-enough-standards/wiki/shared_memory.hpp)

`nes::shared_memory` is the main class of this header. It represents a shared memory segment. On construction, it will create a new, or open an existing, shared memory object. A shared memory object must be mapped into the virtual space of the process in order to be used.

### [nes::shared_memory_option](https://github.com/Alairion/not-enough-standards/wiki/shared_memory.hpp)

`nes::shared_memory_option` is a bitmask type that specifies additional options for `nes::shared_memory`.

## Synopsis

```cpp
namespace nes
{

static constexpr const char* shared_memory_root = /*implementation-defined*/;

enum class shared_memory_option : std::uint32_t
{
    none = 0x00,
    constant = 0x01
};

constexpr shared_memory_option operator&(shared_memory_option left, shared_memory_option right) noexcept;
constexpr shared_memory_option& operator&=(shared_memory_option& left, shared_memory_option right) noexcept;
constexpr shared_memory_option operator|(shared_memory_option left, shared_memory_option right) noexcept;
constexpr shared_memory_option& operator|=(shared_memory_option& left, shared_memory_option right) noexcept;
constexpr shared_memory_option operator^(shared_memory_option left, shared_memory_option right) noexcept;
constexpr shared_memory_option& operator^=(shared_memory_option& left, shared_memory_option right) noexcept;
constexpr shared_memory_option operator~(shared_memory_option value) noexcept;

template<typename T>
struct map_deleter
{
    void operator()(T* ptr) const noexcept;
};

template<typename T>
using unique_map_t = std::unique_ptr<T, map_deleter<T>>;
template<typename T>
using shared_map_t = std::shared_ptr<T>;
template<typename T>
using weak_map_t = std::weak_ptr<T>;

struct raw_map_deleter
{
    void operator()(void* ptr) const noexcept;
};

using unique_raw_map_t = std::unique_ptr<void, raw_map_deleter>;
using shared_raw_map_t = std::shared_ptr<void>;
using weak_raw_map_t = std::weak_ptr<void>;

class shared_memory
{
public:
    using native_handle_type = /*implementation-defined*/;

public:
    constexpr shared_memory() noexcept = default;

    shared_memory(const std::string& name, std::uint64_t size);
    shared_memory(const std::string& name, shared_memory_option options = shared_memory_option::none);

    ~shared_memory();

    shared_memory(const shared_memory&) = delete;
    shared_memory& operator=(const shared_memory&) = delete;

    shared_memory(shared_memory&& other) noexcept;
    shared_memory& operator=(shared_memory&& other) noexcept;

    template<typename T>
    unique_map_t<T> map(std::uint64_t offset, shared_memory_option options = (std::is_const<T>::value ? shared_memory_option::constant : shared_memory_option::none)) const;
    template<typename T>
    shared_map_t<T> shared_map(std::uint64_t offset, shared_memory_option options = (std::is_const<T>::value ? shared_memory_option::constant : shared_memory_option::none)) const;
    
    unique_raw_map_t raw_map(std::uint64_t offset, std::size_t size, shared_memory_option options = shared_memory_option::none) const;
    shared_raw_map_t shared_raw_map(std::uint64_t offset, std::size_t size, shared_memory_option options = shared_memory_option::none) const;
    
    native_handle_type native_handle() const noexcept;
};

}
```

## Example

Here is an example in which we

```cpp

```