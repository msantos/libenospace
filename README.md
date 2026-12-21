# libenospace

libenospace: set disk usage limits for a process

libenospace works by intercepting [`write(2)`](https://man.iscode.ca/write.2) and other system calls using `LD_PRELOAD`.

## Build

```
make
```

## Example

```
# simulate a full disk
LD_PRELOAD=libenospace.so LIBENOSPACE_AVAIL=-1 sh -c "yes > test"

# limit free space to 10Gb
LD_PRELOAD=libenospace.so LIBENOSPACE_OPT=bytes \
    LIBENOSPACE_AVAIL=$((10*1024*1024*1024)) vim
```

## Environment Variables

`LIBENOSPACE_OPT`
: Specify whether the minimum available free disk space is calculated
as a percentage or in bytes:
* percent: percentage of free disk space (default)
* bytes: free disk space in bytes

`LIBENOSPACE_AVAIL`
: Set the minimum free disk space.
* `0`: never enforce disk space limits
* `-1`: always enforce disk space limits
* `>0`: disk usage limit as percentage (default) or in bytes (see `LIBENOSPACE_OPT`)

`LIBENOSPACE_ERRNO`
: Sets the value to return on write failures (default: [ENOSPC](https://man.iscode.ca/write.2#enospc)).

`LIBENOSPACE_DEBUG`
: Write errors and informational messages to stderr.

## Limitations

* libenospace requires the program to be dynamically linked: libenospace
  will not work with statically linked programs or programs directly
  making syscalls
* currently libenospace only enforces usage limits on:
  * extfs (ext2, ext3, ext4)
  * ecryptfs
  * btrfs
* usage limits apply to all filesystems the program accesses
  * For example, a program writing to /home and /opt may have writes to
    /opt succeed while writes to /home fail, if /home does not have the
    minimum available space.
* overhead
  * for regular files, libenospace makes 2 additional syscalls per write(2)
  * for all file descriptors (sockets, pipes, char devices), libenospace calls `fstat(2)`
* disk usage limits do not check the number of inodes
* disk usage limits apply to the following syscalls
  * [write(2)](https://man.iscode.ca/write.2)
  * [writev(2)](https://man.iscode.ca/writev.2)
  * [pwrite(2)](https://man.iscode.ca/pwrite.2)
  * [pwritev(2)](https://man.iscode.ca/pwritev.2)

## Rationale

### Disk Space Is a Shared Resource

If multiple processes share disk space, any process can monopolize usage.

### Processes May Be Isolated Using Linux Containers

Processes can run:
* in separate namespaces
* under unique UIDs
* bind mounting directories on a common disk

### Administrative Privileges

Isolating disk usage usually requires administrative intervention and
dedicating space to each process.

libenospace lets processes opt into disk usage limits without requiring
any special privileges.

## Alternatives

### Bind Mounts

Bind mounts do not support disk usage limits.

### Partitions

New partitions can be created for each process:

* requires root privileges
* a new partition must be created for each process
* depending on the underlying file system and volume management, may be
  inflexible and may require interruption of service

### Loopback Mounts

Create a sparse file on the disk and mount within the container:

* requires root privileges
* since loopback mounts are sparse files, no disk space is used
  * disk images are sparse
    * if the disk mount is not used, actual disk usage is minimal
    * if the disk is used at all, e.g., writing and deleting files,
      the full disk image will eventually be used
  * since the loop device is created on an existing partition, care must
    be taken to leave appropriate space for other processes

### Disk Quota

* requires root privileges
* quotas are per user not per process
* accounting overhead
* the quota system is designed for administrators setting limits for
  human users, not for services running under a dedicated UID

### fuse

* requires root privileges or setuid executables
* alternatives: [fusequota](https://github.com/floriandejonckheere/fusequota)

### Resource Limits

Processes can restrict the maximum writable size of a file by calling
`setrlimit(RLIMIT_FSIZE)`.

If the file size exceeds the limit, the process will be sent a `SIGXFSZ`
signal. By default, the signal will cause the process to exit but the
signal can be ignored:

```shell
#!/bin/bash

set -o errexit
set -o nounset
set -o pipefail

# ignore the signal
# write will return -1
trap '' XFSZ

# disable file writes
ulimit -f 0

# test: File too large
yes > test
```

* no special privileges required
* can be set per process
* only effective if the program writes to one file, e.g., a log
  * the process can write many files of the maximum file size until
    the disk space is full or the inode limit is reached
* if the maximum file size is set to 0, the process can still create 0
  byte files and truncate existing files
