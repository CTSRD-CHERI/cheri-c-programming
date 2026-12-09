## Guidance for allocator implementers

This section provides recommendations for the implementers of heap
allocators on CHERI-enabled systems.
There is also specific guidance on handling alignment and padding required to
take into account bounds imprecision in [Implications for memory-allocator
design](../apis/implications-for-memory-allocator-design.md).

### Overview of typical allocator changes

The essential behaviors of current allocators are not changed with
CHERI: Allocators are responsible for returning pointers to memory storage
that is, under allocator invariants, stable and unique for the lifetime of the
allocation.
However, allocator implementations must be adapted to CHERI C/C++ in order to
implement memory-safety properties such as spatial and temporal safety.

To achieve memory protection for callers, allocators must:

 * align and pad allocations to take into account requirements for capability
   alignment and bounds imprecision;
 * set CHERI capability properties (such as bounds) on returned pointers; and
 * implement support for revocation after `free()`.

CHERI will then ensure that memory accesses to allocations via pointers
satisfy spatial and temporal safety, along with other memory-safety properties.
How CHERI achieves these goals is discussed in greater detail in [Non-aliasing
vs. trapping for memory safety](../cheri-ccpp/nonaliasing-vs-trapping.md).

### Allocating memory

CHERI-aware implementations of `malloc()`, `calloc()` and other functions that allocate heap memory, such as `strdup()`,
must either return a capability holding a `NULL` pointer (on failure), or a capability holding a non-`NULL`
pointer (on success) that:

| Requirement | Rationale |
|-------------|-----------|
| Is valid (i.e., with its tag bit set) | The pointer must be dereferenceable for memory accesses on return. |
| Is unsealed | The pointer must be dereferenceable for memory access on return. |
| Has bounds that permit access to the full requested range of the allocation | The full allocation must be accessible for memory access on return. |
| Has bounds that do not permit access to anything other than the allocated memory | Allow access only to the memory allocation itself, and not either allocator-internal state (enabling a long history of heap corruption attacks or the leakage of privileged capabilities) or other allocations (violating non-aliasing requirements for spatial safety). Allocations may exceed the requested size, for example bounds imprecision can require allocation sizes to be rounded up. |
| Has permissions that allow data load, data store, capability load, and capability store and does not have permission to execute code | C/C++ expect that memory will not only be accessible for read and write, but also that pointers can be held in arbitrary heap memory. Specialised allocators, such as those that are type-aware, are permitted to relax this requirement. However, doing so with the conventional general-purpose C/C++ allocators would break almost all extant software. |
| Be sufficiently aligned to allow capability loads and stores at relative offset 0 from the returned pointer, if the allocation is at least the size of a capability | As with capability load and store permissions, being unable to use pointers stored at pointer alignment within an allocation will break almost all extant software. This alignment requirement also follows from the C specification's rules for memory allocators. |

The allocator must select one of the following choices for each memory allocation:

| Requirement | Rationale |
|-------------|-----------|
| Provide precise bounds | Grant the caller access to exactly the number of bytes requested. For small allocations, bounds compression allows the bounds to be represented precisely. |
| Provide bounds that match a larger underlying allocation | Allocators may round up the requested size, for example to allocator-internal size classes. It is therefore permissible to set the bounds to match the resulting larger allocation, avoiding the need to record the requested size in allocator-internal metadata. |
| Accommodate imprecise bounds with padding | The distance between the bounds is permitted to exceed the requested size when bounds compression does not allow exact representability. Care must be taken to ensure non-aliasing memory by padding allocations so that the bounds include only the allocation and its padding. |

The allocator should:

| Requirement | Rationale |
|-------------|-----------|
| Fill reachable memory within bounds with untagged values before returning a pointer to it | Prevent leakage of capabilities and attacker control of uninitialised pointers by deterministically overwriting newly allocated memory. Otherwise, it may contain capabilities from previous allocations or allocator-internal pointers, such as those used to maintain free lists. The same considerations apply to ordinary data. |

### Freeing memory

CHERI-aware allocators must trap[^free-realloc-fail-stop] or ignore calls to `free()` if the passed capability:
[^free-realloc-fail-stop]: We recommend fail-stop behaviour over alternatives.

| Requirement | Rationale |
|-------------|-----------|
| Is invalid (i.e, with its tag bit unset), except for the `NULL` capability | Only valid pointers – i.e., those that have not been corrupted or already freed can be accepted by `free()`. The only exception is `NULL` as per the C standard.|
| Is sealed | Sealed pointers reflect the imposition of other policies on the allocation. While allocators able to free selected sealed pointers are imaginable, the requirements laid out in this section are not sufficient to do so, and a conservative policy is selected for the C/C++ heap allocator. |
| Has address, bounds, or permissions that differ from those on the original capability returned by `malloc()`, `realloc()` and other functions that allocate heap memory | The requirement to free the original address arises from the C standard. Requiring no changes to capability metadata is a conservative policy and allows the allocator to make minimum assumptions about its own use of the pointer being freed.  This has potential implications if sub-object bounds are used, as a pointer that, for example, has its bounds reduced to cover only the first field of a structure may no longer be used to free the full structure. |

The allocator may:

| Requirement | Rationale |
|-------------|-----------|
| Implement fail-stop semantics if the call fails for one or more of the above reasons | Fail stop rather than potentially allow internal allocator state to be corrupted. This will also prevent entering potentially harmful undefined behaviour in the caller. |
| Disregard invalid `free()` requests, continuing execution | Ignore the improper request rather than potentially allow internal allocator state to be corrupted, enabling improved availability at the cost of potential memory leakage and entry of undefined states in the caller. |
| Implement diagnostic features such as logging, crash dumps, and so on when such usage causes a failure | This design choice applies given either of the above choices, and is recommended to improve diagnostic capacity in the system. |
| Implement semantics that differ from object deallocation | This allows implementers to add new memory-management functionality. For example, the CHERIoT run-time system extends `free()` with the concept of 'claims', adding further memory-safety features (see the [CHERIoT documentation](https://cheriot.org/book/memory.html#heap_claim)). |
| Trap if a double free is detected | A capability used in a double free satisfies all requirements above: it is valid, unsealed and previously returned by `malloc()` or another function that allocates heap memory. Mainstream allocators implement double-free detection, and metadata maintained for capability revocation may in future also be used for this purpose. |

Relating specifically to detecting and preventing use-after-free and
use-after-reallocation, the allocator may:

| Requirement | Rationale |
|-------------|-----------|
| Implement pointer revocation by clearing the tag of capabilities pointing to freed memory | Clearing the tag ensures non-dereferenceability when a pointer is revoked. |
| Make memory within the bounds of the allocation inaccessible when `free()` is called | This may be useful for rapidly detecting use-after-free errors or to allow the reuse of physical memory while deferring revocation of capabilities to freed virtual addresses. Possible implementations include changing page permissions, so that subsequent accesses fault, or only reclaiming physical memory through a mechanism similar to `madvise(..., MADV_FREE)`. Note that if an `mmap()`-allocated object is partially unmapped, the freed address space cannot be reused until the remainder is unmapped[^reservations]. Consequently, unmapping the freed memory is not advisable in most cases. |
| Revoke capabilities to the storage immediately upon free | This is not required as larger CHERI systems will not be able to implement this behaviour efficiently. However, it is permitted as this will tighten implementations from non-aliasing temporal safety to precise temporal safety, which may be efficient in smaller designs. |
[^reservations]: Refer to the [Reservations subsection](https://man.cheribsd.org/cgi-bin/man.cgi/dev/mmap#RESERVATIONS) of CheriBSD's mmap(2) man page for further details.

### Reallocating memory

The allocator must trap[^free-realloc-fail-stop] or, alternatively, return `NULL` and set `errno` on calls to `realloc()` or `reallocarray()`[^realloc-and-reallocarray] if the passed capability:
[^realloc-and-reallocarray]: Both are referred to as `realloc()` in the remainder of this section.

| Requirement | Rationale |
|-------------|-----------|
| Violates any of the properties checked for in `free()` | In effect, reallocation is a request to free memory. |

The allocator must:

| Requirement | Rationale |
|-------------|-----------|
| Return a capability with the same properties as those defined for `malloc()` | Analogous to the rationale in the table above, reallocation constitutes a request to allocate new heap memory. |

The allocator must not:

| Requirement | Rationale |
|-------------|-----------|
| Return a new capability that has an identical address to the passed argument but differs in its bounds or other metadata | This requirement arises from the observation that callers to `realloc()` will compare the passed pointer (or to avoid the associated undefined behavior[^realloc_ub], an integer derived from it) to the returned pointer to establish whether the memory was reallocated. If it was, it is frequently the case that they will use the passed pointer rather than the returned one, since they are assumed to be interchangeable which may result in the use of the wrong provenance and the wrong bounds. Rather than allowing this situation to occur, we require reallocation. This design choice eliminates extend- and shrink-in-place optimisations, but those are rare even in allocators that implement them. |
| Return memory which is still referenced by freed but not yet revoked pointers, including the one passed to `realloc()` | Allowing this would violate temporal safety, as unrevoked capabilities would grant access to part or all of the new allocation. We caution against designs that encourage use of the capability passed to `realloc()`, for example by overlapping the new allocation with the old one. Using that capability, or capabilities derived from it, is error-prone, because they may be revoked at any time, their bounds may not cover the entire new allocation, and they may grant access to memory that no longer belongs to any allocation after `realloc()` returns. |
[^realloc_ub]:  The C standard states that, after a successful call to `realloc()`, the original pointer passed to it is invalidated, even if the allocation is not moved. This means that any use of the pointer (even comparison) is undefined.

The allocator should:

| Requirement | Rationale |
|-------------|-----------|
| Overwrite any newly accessible memory with untagged values before returning a pointer to it | As for `malloc()` |

The allocator may:

| Requirement | Rationale |
|-------------|-----------|
| Return the capability passed to it unmodified and reuse the exisiting allocation | To reduce reallocation costs, this is permitted if the requested size fits within the existing underlying allocation. |
| Implement fail-stop semantics if the call fails for one or more of the above reasons | As for `free()` |
| Disregard invalid `free()` requests, continuing execution | As for `free()` |
| Implement diagnostic features such as logging, crash dumps, and so on when such usage results in a failure. | As for `free()` |
