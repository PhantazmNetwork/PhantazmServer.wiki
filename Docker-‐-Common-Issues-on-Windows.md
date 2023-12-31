# Docker with Hyper-V Backend

## Can't Create Container — Path Not Found

Sometimes, container creation fails with the error message being that it can't find `setup.sh` or one of the Gradle modules on the specified path. This is because your files' line endings are CRLF whereas they need to be LF, since they're intended to run on an emulated Linux OS.

### Solution

Convert the erroring files, but preferably the _whole_ repository, to use LF endings.

If you're not working with projects that need to run in Windows, since this is a global settings change, you should run `git config --global core.autocrlf false` in Git Bash so that it doesn't auto-convert LF files into CRLF whenever you clone the repo.

## Can't Create Container — Shell Errors, Etc.

These sometimes occur because you're using the wrong type of container, i.e. they're set to emulate Windows instead of Linux.

### Solution

Using Docker Desktop, when you right click on its hidden icon, select "Switch to Linux containers..." If you are already using Linux, this will say "Switch to Windows containers..." instead.

## Disk Thrashing / Very High Disk I/O

**WARNING: If you notice Docker maximizing your disk's I/O (read and write) bandwidth for a prolonged amount of time, the recommended practice is to force shut down your computer _even_ if you have unsaved work. Severe thrashing can corrupt your host system, especially any running software!**

**When this happens, don't bother trying to kill Docker. With all read/write bandwidth occupied by the containers, your computer is likely so slow that it would take a long time to do so — the longer you wait, the higher the likelihood of damage.**

The reason why this happens is because you didn't allocate enough memory to the Docker VM. Hyper-V works by pre-allocating all of the memory; this means that the allocated RAM can't be used by the rest of the host while the VM is online, and the RAM amount doesn't dynamically update when the VM runs out of available memory for itself. When the second occurs, this means that the VM must rely on a swap space if Docker is configured to provide it.

The swap space is the Linux equivalent of Windows' paging file, also known as _virtual memory_, the function of which is based on making use of your storage drive as supplementary RAM. When the available _physical memory_ is way too low, there's a noticeable hike in disk I/O for this reason.

The minimum you should allocate is 4 GB. The containers were observed to run on ~3.58 GB RAM utilization while idle.

### Solution

Through `Hyper-V Manager`:
1. On the leftmost panel, find your computer name. Click on it.
2. In the middle panel (Virtual Machines), click on DockerDesktopVM. If you just installed Docker and never used a Hyper-V VM for anything else, this is likely the only option you'll have.
3. In the rightmost panel (Actions), ignore everything under the [computer name] tab. Click on Settings under DockerDesktopVM.
4. In the window that pops out, click on Memory.
5. In the topmost option, labelled "Specify the amount of memory that this virtual machine can use", specify 4096 or above. Take care because the unit used is a MB, not a GB. Make sure that you leave enough memory for your system to run.

Through `Docker Desktop`:
1. Open Settings from the top of the window.
2. Switch to Resources.
3. Under Memory Limit, change the RAM slider to 4 GB or above. If Docker isn't giving you this option, that most likely means that your computer's maximum RAM is too low. In that case, the recommended action is to upgrade your hardware.

## DockerDesktopVM Failed to Start — Could not initialize memory, Etc.

If you're getting one of these errors:

`'DockerDesktopVM' could not initialize memory: Not enough memory resources are available to complete this operation (0x8007000E)`

Or

`'DockerDesktopVM' Microsoft Video Monitor: Failed to finish reserving resources with Error 'Unspecified error' (0x80004005)`

This means that you don't have enough free memory in your system to commit pre-allocated memory to the Docker Engine. However, it sometimes fails even when you _do_, but the resulting in-use memory would be very close to the system limit, i.e. if you have 16 GB total installed, and running software on your system is already using 9 GB, and you set Hyper-V to allocate 6 GB to the VM (bringing it to 15/16 GB utilization), you may see these errors.

### Solution

Close all non-critical running applications and services, and let the Docker Engine finish launching before you consider reopening them. The last step is not recommended if you'd hit the system max doing so.

IntelliJ in particular should be restarted after every pull that causes Gradle to rebuild the project model, because the memory that it reserves typically doesn't get released until you do.

## Launching Through IntelliJ — 