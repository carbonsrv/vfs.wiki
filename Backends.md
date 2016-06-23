# Backends

VFS supports multiple backends. You can implement them on your own, too, if you want.

There are a couple backends by default, however.

# Generic backends
Generic backends are always there.
## `native` Backend
This backend uses `io.open` and other native Lua I/O functions to make a simple. yet complete, backend.

Initialize it with `vfs.new(drivename, "native", "/root/path")`.

Example:
```lua
vfs.new("temp", "native", "/tmp") -- Create the drive "temp" with the native backend with its root set to /tmp.

vfs.write("temp:/test.txt", "Hello World!") -- writes /tmp/test.txt on the real file system.

print(vfs.read("temp:/test.txt"))
-- Prints "Hello World!" to the console
```

# `carbon` Backends
These backends are only there if used from [Carbon](https://github.com/carbonsrv/carbon).

Note: [Carbon](https://github.com/carbonsrv/carbon) bundles `vfs`, no need to have it installed somewhere else.
## `physfs` Backend
This one behaves similar to the `native` backend, however, no writing is allowed.

"Why would anyone use this?". you might wonder. Well, `physfs` can mount archives like `zip` files, too.

Initialize it with `vfs.new("compressed", "physfs", "/path/to/compressed_assets.zip"[, already_mounted])` and use it like every other backend, but read-only, so no `write`, `mkdir` and `delete`.

Warning: Do not mount the same archive twice under a different drive name without unmounting. If you mounted it already and want to use it from a different thread, just set `already_mounted` to true: It will not unmount the drive automatically, nor mount it twice.

## `shared` Backend
This one is special.

Some backends do not like being initialized multiple times, but you still want to...
* Share `cwd` set with `vfs.chdir` across threads
* Force syncronous usage

To share a backend, all you need to do is `vfs.new(myshareddrive, "shared", real_backend[, options...])`, substituting `real_backend` with the backend you want your shared drive to use and on every thread you want to use said shared drive, just do `vfs.new(myshareddrive, "shared")`.
