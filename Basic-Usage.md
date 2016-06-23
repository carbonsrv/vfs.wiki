# Basic Usage
The basic usage of vfs is described as follows:

## `vfs.new(drivename, backend[, options...])`

`vfs.new` creates drives, on which you run operations on.

`drivename` is self explanatory: It is the drives name as a string.

`backend` is one of the available backends, see the Backends wiki page for more info.

Any additional arguments get passed through to the `backend`.

## `vfs.operation(vfspath, args)`
Most functions have this usage scheme. The operation can be one of the supported ones from the `backend`.

Generally, `vfs.read(vfspath):string` and `vfs.exists(vfspath):boolean` should almost always be implemented.

Now, `vfspath` is in the form of `[drive:]/hello/i/am/a/file.txt`. If `drive` is not contained in the path, you must set a default drive with `vfs.set_default_drive(drivename)`

## `vfs.set_default_drive(drivename)`
Sets the default drive to be used when paths do not include a drive to use.

# Helpers and more
These helpers are useful when you want to make your own backends.
## `vfs.abspath(relative_path, base_path):string`
This method resolves `relative_path` to an absolute path.

Example:
```lua
print(vfs.abspath("../../bad/path", "/a/wonderful/path"))
-- Prints "/a/bad/path" to the console.
```

## `vfs.is_relative(path):bool`
Checks wether `path` is a relative path or not.