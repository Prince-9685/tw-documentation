**Smart Pointers in C++**

Smart pointers are a type of dynamic memory allocation in C++ that automatically manage the memory of an object, reducing the risk of memory leaks and dangling pointers. There are 
several types of smart pointers in C++, each with its own strengths and weaknesses.

**1. `unique_ptr`**

`unique_ptr` is a non-copyable, non-movable smart pointer that owns and manages another object through a pointer. It is the recommended choice for most use cases.

**Key aspects:**

*   **Exclusive ownership**: `unique_ptr` has exclusive ownership of the object it points to, preventing multiple `unique_ptr` instances from sharing the same object.
*   **No copying**: `unique_ptr` cannot be copied, as this would create multiple owners of the object, violating the exclusive ownership rule.
*   **No moving**: `unique_ptr` cannot be moved, as this would transfer ownership to another `unique_ptr`, which is not allowed.
*   **Automatic memory deallocation**: When a `unique_ptr` goes out of scope, its object is automatically deleted.

**Example:**
```cpp
#include <memory>

int main() {
    std::unique_ptr<int> ptr(new int(10));
    // ptr is the sole owner of the int object
    // when ptr goes out of scope, the int object is automatically deleted
    return 0;
}
```
**2. `shared_ptr`**

`shared_ptr` is a copyable, movable smart pointer that shares ownership of an object through a reference count. When the reference count reaches zero, the object is automatically 
deleted.

**Key aspects:**

*   **Shared ownership**: `shared_ptr` allows multiple instances to share the same object, as long as the reference count remains non-zero.
*   **Copyable**: `shared_ptr` can be copied, which increases the reference count of the shared object.
*   **Movable**: `shared_ptr` can be moved, which transfers ownership to another `shared_ptr`.
*   **Automatic memory deallocation**: When the reference count reaches zero, the object is automatically deleted.

**Example:**
```cpp
#include <memory>

int main() {
    std::shared_ptr<int> ptr1(new int(10));
    std::shared_ptr<int> ptr2 = ptr1; // ptr2 and ptr1 share ownership
    // when ptr1 and ptr2 go out of scope, the int object is automatically deleted
    return 0;
}
```
**3. `weak_ptr`**

`weak_ptr` is a non-owning smart pointer that observes a `shared_ptr`. It does not participate in the reference count and can be used to break circular references.

**Key aspects:**

*   **Non-owning**: `weak_ptr` does not own the object it points to and does not participate in the reference count.
*   **No memory deallocation**: `weak_ptr` does not automatically delete the object when it goes out of scope.
*   **Observer**: `weak_ptr` can be used to observe a `shared_ptr` and check if the shared object still exists.

**Example:**
```cpp
#include <memory>

int main() {
    std::shared_ptr<int> ptr(new int(10));
    std::weak_ptr<int> weakPtr = ptr; // weakPtr observes ptr
    // when ptr goes out of scope, the int object is not deleted
    return 0;
}
```
**Comparison of Smart Pointers**

|  | `unique_ptr` | `shared_ptr` | `weak_ptr` |
| --- | --- | --- | --- |
| **Ownership** | Exclusive | Shared | Non-owning |
| **Copyable** | No | Yes | No |
| **Movable** | No | Yes | No |
| **Memory deallocation** | Automatic | Automatic | No |
| **Use cases** | Most use cases | Circular references, shared ownership | Observer pattern |

In summary, `unique_ptr` is the recommended choice for most use cases due to its exclusive ownership and automatic memory deallocation. `shared_ptr` is suitable for shared ownership 
scenarios, while `weak_ptr` is used for observing a `shared_ptr` and breaking circular references.
