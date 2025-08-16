# Simple Memory Allocator

A basic implementation of a memory allocator in C, designed to mimic the behavior of the standard C library functions `malloc`, `calloc`, `realloc`, and `free`. This project is intended for educational purposes, to help understand how memory allocation works in C.

## Features

* `malloc`: Allocates a block of memory of a specified size.
* `calloc`: Allocates a block of memory of a specified size and initializes it to zero.
* `realloc`: Resizes a previously allocated block of memory.
* `free`: Releases a block of memory back to the allocator.

## Note

This implementation is **not** intended for production use. It is a simplified and inefficient memory allocator, designed to illustrate the basic concepts of memory allocation in C. In particular:

* Memory is not managed efficiently, leading to fragmentation and wasted space.
* Error handling is minimal and may not cover all possible edge cases.
* The allocator does not support multi-threading or concurrent access.

## Learning Objectives

This project aims to help learners understand the basics of memory allocation in C, including:

* How memory is allocated and deallocated using `malloc`, `calloc`, `realloc`, and `free`.
* How memory is laid out in memory, including the concept of a "heap".
* How memory fragmentation can occur and how it affects performance.

## Building and Testing

To build and test this project, simply compile the `mem_allocator.c` file and run the resulting executable. The `main` function provides a simple test harness to exercise the memory allocator functions.

## Acknowledgments

This project was inspired by various online resources and tutorials on C programming and memory allocation, including:

* [Memory Allocators 101: Write a Simple Memory Allocator](https://arjunsreedharan.org/post/148675821737/memory-allocators-101-write-a-simple-memory) by Arjun Sreedharan.

## Special Thanks

* Arjun Sreedharan for his excellent tutorial on memory allocators, which served as a starting point for this project.