# Generic Dynamic Array Implementation in C++

A reusable, template-based Dynamic Array implementation built entirely from scratch in C++, without relying on the Standard Template Library (`std::vector`).

This project demonstrates how dynamic arrays manage memory, resize themselves, and support common array operations while emphasizing object-oriented and generic programming concepts.

---

## Features

* Template-based implementation (`template<class T>`)
* Dynamic memory allocation
* Automatic resizing
* Insert elements at any position
* Insert at the beginning
* Insert at the end
* Insert before or after an index
* Delete elements by index
* Delete by value
* Delete first and last elements
* Update array elements
* Search for values
* Reverse the array
* Clear the array
* Check if the array is empty
* Retrieve array size
* Print array contents

---

## Technologies Used

* C++
* Object-Oriented Programming (OOP)
* Templates
* Dynamic Memory Allocation
* Generic Programming
* Arrays
* Memory Management

---


## Requirements

* C++11 or later
* Any C++ compiler
* Visual Studio, VS Code, Code::Blocks, or another compatible IDE

---

## Build and Run

1. Clone the repository.

```bash
git clone https://github.com/your-username/cpp-dynamic-array.git
```

2. Open the project in your preferred IDE.

3. Build and run the application.

---

## Example Usage

```cpp
clsMyDynamicArray<int> array(5);

array.SetItem(0, 10);
array.SetItem(1, 20);
array.SetItem(2, 30);

array.InsertAtBeginning(100);

array.PrintList();
```

---

## Available Operations

| Function            | Description                      |
| ------------------- | -------------------------------- |
| SetItem()           | Update an element                |
| GetItem()           | Retrieve an element              |
| Resize()            | Resize the array                 |
| InsertAt()          | Insert at a specific index       |
| InsertAtBeginning() | Insert at the beginning          |
| InsertAtEnd()       | Insert at the end                |
| InsertBefore()      | Insert before an index           |
| InsertAfter()       | Insert after an index            |
| DeleteItemAt()      | Delete by index                  |
| DeleteItem()        | Delete by value                  |
| DeleteFirstItem()   | Delete the first element         |
| DeleteLastItem()    | Delete the last element          |
| Find()              | Search for a value               |
| Reverse()           | Reverse the array                |
| Clear()             | Remove all elements              |
| Size()              | Return the current size          |
| IsEmpty()           | Check whether the array is empty |

---

## Learning Objectives

This project demonstrates:

* Dynamic memory allocation using `new` and `delete[]`
* Generic programming with templates
* Manual implementation of a dynamic array
* Memory resizing techniques
* Object-oriented programming principles
* Building reusable data structures from scratch

---

## Future Improvements

* Implement automatic capacity growth (similar to `std::vector`)
* Separate **size** from **capacity**
* Add bounds checking with exceptions
* Implement copy constructor
* Implement copy assignment operator
* Implement move constructor and move assignment operator
* Add iterators
* Improve performance by reducing reallocations
* Add unit tests

---


## Author

Developed by Hamza Amro.
