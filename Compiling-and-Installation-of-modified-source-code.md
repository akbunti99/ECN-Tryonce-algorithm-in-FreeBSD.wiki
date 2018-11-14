# Compilation and installation of modified source code
## Step 1:
Go to the source directory.

   cd /usr/src
## Step 2:
Compile the world, everything except the kernel. (This step takes almost 4 hours varying hardware to hardware.)

    make buildworld
## Step 3: Building a custom kernel
The standard FreeBSD kernel is based on a kernel config file called GENERIC. The GENERIC kernel includes the most commonly-needed device drivers and options.Kernel config files are located in /usr/src/sys/arch/conf/, where arch is the output from uname -m.On most computers, that is amd64, giving a config file directory of /usr/src/sys/amd64/conf/.

A custom config file can be created by copying the GENERIC config file. In this example, the new custom kernel is named MYKERNEL

   cp /usr/src/sys/amd64/conf/GENERIC /root/MYKERNEL
   cd /usr/src/sys/amd64/conf
   ln -s /root/MYKERNEL
The custom kernel is built by setting KERNCONF to the kernel config file on the command line:(This step takes almost 30 minutes)

   make buildkernel KERNCONF=MYKERNEL
## Step 4: Installing the Compiled Code
After the buildworld and buildkernel steps have been completed, We built a custom kernel so, KERNCONF must also be set to use the new custom kernel

    cd /usr/src
    make installkernel KERNCONF=MYKERNEL
    shutdown -r now
    cd /usr/src
    make installworld
    shutdown -r now
 