# Chapter 5 — File system operations

## Differences from the printed book

The code in this directory differs from the listing in the book in one file:
`ztree.zig`. The change fixes the memory usage problem reported in
[issue #4](https://github.com/mactsouk/zigSP/issues/4).

The fix is applied on the `main` branch (Zig 0.17). The output of the program
and its command line options are the same as in the book.

### The problem

The printed version of `ztree` needs more and more memory as it visits more
files. Nothing is released until the program ends, so a large directory tree
requires tens or even hundreds of megabytes:

```bash
zig run ztree.zig -- --all /
```

### The cause

The printed version passes the arena of the program to `printTree()`:

```zig
const allocator = init.arena.allocator();
```

For each directory, `printTree()` allocates a copy of every file name, a copy
of every symbolic link target, the list that holds them and the prefix used
for drawing the subdirectories. All of them are useless once the directory has
been printed.

However, `init.arena` is released only when `main()` returns. This is not a
leak in the strict sense, because the memory is eventually freed, but the
program keeps the names of all the files it has visited, when it only needs
the ones between the root directory and the current directory.

### The fix

Each call to `printTree()` creates its own arena and releases it when it
returns:

```zig
var arena: std.heap.ArenaAllocator = .init(backing_allocator);
defer arena.deinit();
const allocator = arena.allocator();
```

The rest of the function allocates memory exactly as before. The `defer`
statement also covers the cases where `printTree()` returns an error.

| Location | Printed version | This repository |
|---|---|---|
| `main()` | passes `init.arena.allocator()` to `printTree()` | passes `std.heap.page_allocator` |
| `printTree()` parameter | `allocator` | `backing_allocator` |
| `printTree()` body | uses the allocator of the caller | creates an arena for the current directory |
| Recursive call | passes `allocator` | passes `backing_allocator` |

The recursive call has to pass `backing_allocator`. Passing `allocator` would
create the arena of the subdirectory on top of the arena of its parent, and
the memory would not go back to the operating system until the parent
directory is finished.

`init.arena` is still used for the command line arguments, because they are
needed until the program ends.

### The results

Listing `/System/Library` on a macOS machine (468,827 lines of output, median
of five runs of the compiled executable):

| Version | Build mode | Peak memory | Time |
|---|---|---|---|
| Printed version | Debug | 64.8 MB | 3.21 s |
| This repository | Debug | 4.1 MB | 3.42 s |
| Printed version | ReleaseFast | 63.5 MB | 2.79 s |
| This repository | ReleaseFast | 2.9 MB | 2.95 s |

Peak memory now depends on how deep the tree is and on how many entries the
directories of the current path have, not on the total number of files.

You can repeat the measurement with `/usr/bin/time -l` on macOS or
`/usr/bin/time -v` on Linux:

```bash
zig build-exe -O ReleaseFast ztree.zig
/usr/bin/time -l ./ztree --all /System/Library > /dev/null
rm ztree
```

Compile the program first and measure the executable, as shown above. Do not
measure `zig run` on Linux, because two programs run one after the other in the
same process:

1. The Zig compiler, which builds `ztree` and needs a lot of memory.
2. `ztree` itself, which replaces the compiler and needs a few megabytes.

`/usr/bin/time` reports a single number for the process, which is the highest
memory usage of the two. This is the memory of the compiler, not of `ztree`.

### What about `init.gpa`?

Another solution, which was proposed in the issue, is to use `init.gpa` and
free each name, link target, list and prefix separately. This is also a
correct fix. In ReleaseFast mode it needs 3.5 MB for the same directory.

In Debug mode, `init.gpa` is a `std.heap.SafeAllocator` that records a stack
trace for every allocation. The cost of these stack traces depends on the
operating system:

- On Linux, Zig caches the information needed for walking the stack. The
  memory usage stays low, as reported in the issue.
- On macOS, Zig 0.17.1 has no such cache. It computes the same information
  again for each stack trace and does not release the memory used for it. On an
  Apple silicon machine, listing `/System/Library` took 75 seconds and 559 MB.

The macOS numbers come from the compiled executable, not from `zig run`. They
are a limitation of the Debug mode stack traces on that platform and not a
problem of the `init.gpa` approach.

This repository uses an arena per directory because it groups the small
allocations of a directory into a few large ones, which performs well on both
platforms and in all build modes. Additionally, there are no individual
`free()` calls to forget.

### Rule of thumb

- Use `init.arena` for data that is needed until the program ends.
- Use a separate `std.heap.ArenaAllocator` for data that is needed until a
  unit of work ends, such as a directory, a request or a loop iteration.
- Use `init.gpa` when each allocation has its own lifetime.
