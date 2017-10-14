How to store resource pack data?

100% Need:

- Compression
- Memory mapping for small files -- eliminate FS overhead
- Logical + Extensible system

### Idea 1
zip / zstd compressed files. Possibly split into chunks of X size.

Pros:
- ez implement
- good compression

Cons:
- mostly out of our control
- lookup is in directories
- hard to mmap?

### Idea 2
combined zstd with custom storage format.

1 + `x` files:
- index file -- lists where certain files can be found
    - index could be per file type or file id, or both?!
- `x` files: files with actual data

both files stored in a directory, `x` files compressed with zstd

Pros:
- easy to mmap -- just mmap the file we need
- well compressed
- no overhead in data-files, index stores offset information

Cons:
- need to write it ourselves
- self-maintained too

#### Index File Format
```
<Number of Entries: int32>
[Entries: repeated Entry
    Entry: [
        <resource ID: string>
        <resource type: byte>
        <file index: byte>
        <file offset: int64>
        <file size: int32>
    ]
]
```
