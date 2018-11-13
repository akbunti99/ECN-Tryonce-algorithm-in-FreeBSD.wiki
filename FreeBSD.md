# FreeBSD

* ### What is FreeBSD? 
* ### FreeBSD installation in VirtualBox
* ### Difference between Packet loss and ECN (technique of congestion control)

### What is freeBSD?

About:

FreeBSD is a free and open-source Unix-like operating system descended from Research Unix via the 'Berkeley Software Distribution' (BSD).The first version of FreeBSD was released in 1993.

### FreeBSD vs Linux:

FreeBSD has similarities with Linux, with two major differences in scope and licensing: FreeBSD maintains a complete system, i.e. the project delivers a kernel, device drivers, userland utilities, and documentation, as opposed to Linux only delivering a kernel and drivers, and relying on third-parties for system software.and FreeBSD source code is generally released under a permissive BSD license, as opposed to the copyleft GPL used by Linux.

### Uses:

As a general purpose operating system FreeBDS is used as Server, Desktop, Embedded systems

### Networking:

FreeBSD's TCP/IP stack is based on the 4.2BSD implementation of TCP/IP which greatly contributed to the widespread adoption of these protocols.FreeBSD also supports IPv6, SCTP, IPSec, and wireless networking.

### Kernel:

FreeBSD's kernel provides support for some essential tasks such as managing processes, communication, booting and filesystems. FreeBSD has a monolithic kernel,[75] with modular design. Different parts of the kernel, such as drivers, are designed as modules. The user can load and unload these modules at any time.

### FreeBSD and Other OS

FreeBSD source code is generally released under a permissive BSD license, Due to its licensing, much of FreeBSD's codebase has become an integral part of other operating systems, such as Apple's Darwin (the basis for macOS, iOS, watchOS, and tvOS), FreeNAS (an open-source NAS/SAN operating system), the Nintendo Switch system software,and the system software for Sony's PlayStation 3 and PlayStation 4.

### FreeBSD installation in VirtualBox
*Installation using IOS image:
*Download IOS image from here [amd64]
*For more detail check [here]
### Difference between Packet loss and ECN
Active queue management mechanisms may use one of several methods for indicating congestion to end-nodes. One is to use packet drops, as is currently done. However, active queue management allows the router to use the Congestion Experienced (CE) codepoint in a packet header as an indication of congestion, instead of relying solely on packet drops. This has the potential of reducing the impact of loss on latency-sensitive flows.