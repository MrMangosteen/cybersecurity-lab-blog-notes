By the Linux Foundation

Reminder: Course expires after 90 days (February 28, 2027)

Goal: Attempt to learn Linux, especially how to navigate directories and understand terminal commands in order to better apply these skills to the cybersecurity lab.
# **Important Details**

Overview of Linux:
	Linux powers: 
		- 100% of supercomputers
		- Majority of internet servers
		- A billion Android devices

Important Pieces of Context:
- Linux is ever-evolving
- Key concepts will be repeated to refresh memory

Can view manual for certain Linux commands, programs, or topics by typing in terminal:
	'man \<topic\>'
	Ex: 'man ls'

Placeholders will be types in angle brackets 
	Ex: '\<insert-file-here\>'

---
# **Linux Philosophy and Concepts**
### Core Concepts

- Linux kernel "talks" to the hardware and allows programs to run
- Largest software project ever
- Constantly updated
### History

- Created by Linus Torvalds in 1991
- Re-licensed under General Public License (GPL) by the Free Software Foundation (FSF) in 1992
- Combining the kernel with other system components created new systems called Linux Distributions (Distros) in mid-90s
	- Mint
	- Arch
	- Nobara
	- Ubuntu
	- Steam OS

Timeline:
	- 1991: Linux announced
	- 1992: Linux is now open source
	- Mid 90s: First distros made 
		- Debian
		- Slackware
	- 1998: Major companies adopt Linux
	- Red Hat Enterprise Linux (RHEL)
	- 2005: Git created
		- Version control system to manage dev.
	- 2007: Android announced and based on Linux
	- 2017: Linux dominates cloud. Standard OS for cloud infrastructure
	- 2024: 90% of public cloud workloads and most servers run Linux

### Philosophy

- Constantly updated worldwide

- Like UNIX, Linux organizes data with a hierarchical filesystem
	- Top is the root directory represented by ( / ).
- Treats many system parts like files
	- Easier user interaction
- Can run many processes and support many users on same system
- Built-in networking capabilities
- Relies on background service processes called daemons to efficiently handle system and network tasks

### Community

- Linux is built on collaboration and sharing knowledge
	- Where to connect with others:
		- Chat platforms
		- Online communities
		- Collaborative projects
		- Mailing lists
		- Community events
### Terminology

Key terms:
	- Kernel: The brain. Communicates with hardware to interact with applications
	- Distributions: Collection of software making up a Linux-based OS
		- Ex: Red Hat Enterprise Linux, Fedora, Ubuntu, Debian, Gentoo
	- Boot loader: Program that boots OS
		- Ex: GRUB, ISOLINUX
	- Service: Program running as background process
		- Ex: httpd, nfsd, ntpd, ftpd, and named.
	- Filesystem: Method for storing and organizing files
		- Ex: ext3, ext4, FAT, XFS, NTFS, and Btrfs
	- X window system: Graphical subsystem of most Linux systems
	- Desktop Environment: Graphical user interface on top of OS
		- Ex: GNOME, KDE, Xfce, and Fluxbox
	- Command line: Interface for typing commands on top of OS
	- Shell: Command line interpreter. Instructs OS to perform tasks and commands
		- Ex: bash, tcsh, zsh

### Distributions

- Kernel is the heart of all Linux systems. Controls resources such as CPU, memory, and connected devices
- Needs additional components, system libraries, utilities, applications, and usually a desktop environment
	- This combined is called a Linux system

- Distros package kernel, software tools, and system utilities, along with libraries and desktop environments
- Each component usually developed by different open-source projects
	- Distros bring all these together

Tools and apps needed in a distro
	- Compilers to build software
	- Debuggers
	- Core libraries apps rely on
	- Graphics system to display visuals
	- Desktop environment to define look and feel
	- Package managers to help install, update, or remove software

# **Linux Basics and System Startup**

#### Objectives:
- Explain what a Linux filesystem is
- Differentiate between a disk partition and filesystem, describing each other's functions
- Outline stages of Linux boot process
- Prepare computer for Linux installation
- Perform basic Linux installation on computer

## Linux Distro Installation
#### 3 Primary Linux Distros
- Red Hat Family Systems (CentOS and Fedora)
	- Fedora serves as upstream testing platform for RHEL
	- CentOS is a close clone of RHEL
	- Supports many hardware platforms
	- Uses dnf, RPM-based package manager
	- Widely used by enterprises that host own systems
- SUSE Family Systems (openSUSE)
	- SUSE Linux Enterprise Server (SLES) is upstream of openSUSE LEAP
	- Uses RPM-based zypper package manager
	- Includes YaST (Yet another Setup Tool) app for system administration purposes.
	- SLES is widely used in retail
- Debian Family Systems (Ubuntu and Linux Mint)
	- Purely open source
	- Debian is upstream for Ubuntu which is upstream for Linux Mint
	- Uses DPKG-based APT package manager
	- Ubuntu is widely used for cloud deployments

#### Recommended Installation Methods

Distros provide downloadable installation media, usually as an ISO image that can be written to a DVD or USB drive
	- Images can be used to install Linux or run it temporarily

Download installation media based on 2 factors:
	- System's architecture
	- Image's package content

Minimal network installs require less downloading but might take longer based on internet speed.

Methods:
	- Virtual machine
		- Runs inside host machine from program called a hypervisor
		- Safest
		- Requires CPU and memory resources
	- Live media
		- Runs from removable device
		- Safe
		- Changes don't persist after reboot
	- Native installation
		- Installs Linux directly on hardware

#### Checklist before Install

- Backup data
- Verify architecture
- Check hardware compatibility
- Watch demos

#### Choosing Right Distro

Consider:
- System's primary role?
- What software does organization rely on?
- Available storage?
- Frequency of package updates?
- How long does a release need to stay supported?
- Hardware?

#### Planning Install

Most distro installers provide sensible layouts that works well. Usual default might make:
	- One large partition for root filesystem
	- Smaller swap partition used as overflow space

Security Setup
	- Set password for root (superuser) account or give regular user administrative privileges
	- Create regular user for daily use

#### Install Methods

Most distros support network install
	- Machine boots from minimal image, small enough to fit on USB drive or loaded over network, then downloads remaining packages from server during install.
	- Network boot protocol is called PXE (Preboot Execution Environment)
		- Allows machine to receive boot image from server on local network without local media

Auto Install
	- Usually for deploying Linux across many machines
	- Pre-configured config file provides installer's required answers in advance

## Boot Process

Boot Process: Power ON -> BIOS -> Master Boot Record (MBR) or EFI Partition -> Boot Loader (e.g. GRUB) -> Kernel -> Initial RAM disk - initramfs -> /sbin/init (parent process) -> Command Shell using getty -> Graphical User Interface

#### BIOS - 1st step

- Course focuses on x86 architecture

Basic Input/Output System (BIOS) begins startup process when computer is powered on

BIOS - Small program stored on read-only memory (ROM) chip on computer motherboard
	- First thing that runs on power-up before OS is involved
BIOS runs series of checks and initializations called Power-On Self Test (POST)
	- Ensures computer is functioning before OS loads

#### Master Boot Record (MBR), EFI Partition, and Boot Loader

Once POST is complete, control passes from BIOS to boot loader
- The boot loaders is usually stored on hard disk or solid-state drive (SSD)

Boot loader resides in boot sector of traditional BIOS/MBR systems
More modern systems that used (Unified) Extensible Firmware Interface (EFI or UEFI), it is stored in EFI partition
- System gets info such as date, time, and hardware config from CMOS. Retains data even when system is powered off.

Boot Loaders:
- GRUB (GRand Unified Boot Loader) - Most common for Linux
- ISOLINUX - Used for removable media
- DAS U-Boot - Commonly used for embedded systems and appliances

#### Boot Loader in Action

Two main stages:
	- For BIOS/MBR:
		1. Boot loader has partition table to locate bootable partition
		2. Loads second-stage boot loader into RAM (Random Access Memory)
	- For EFI/UEFI method:
		- UEFI firmware reads boot manager data to determine what UEFI app should be launched and where it is located (which disk and partition contain the EFI System Partition (ESP))
		- Firmware launches defined UEFI app (Ex: GRUB) as specified in boot entry
		- More complex, but more flexible and customizable
		Second-stage boot loader is usually under the/boot directory
			1. Splash screen appears, letting you select OS and/or kernel version to boot
			2. Once OS/kernel selected, boot loader loads kernel into RAM and passes control to OS.
		- Kernel usually needs to uncompress itself

#### Initial RAM Disk

- Once kernel uncompresses and completes checks, it needs to mount root filesystem to access system tools, but drivers needed to talk to hardware are often on the same filesystem
	- System uses Initial RAM Disk (initramfs) as temp bridge

- initramfs is a small, compressed filesystem image boot loader pulls into mem alongside kernel
	Acts as specialized toolkit to prepare system for final environment
	- Driver loading via udev
		initramfs uses udev (user device) system to scan hardware
		Identifies present mass storage controllers and matching drivers
		loads them kernel can "see disk"
	- Filesystem Support
		Provides kernel with logic needed to read filesystem type
	- Validation and Mounting
		Once hardware is reachable, initramfs locates root filesystem, checks for errors, and prepares it for final mounting process

Transition to OS
	1. mount program attaches physical storage to point in system hierarchy (mount point), notifying OS filesystem is live
	2. System performs "switch root," pivoting from temp initramfs to real root filesystem on disk
	3. initramfs is wiped to save space. Control passed to init program (/sbin/init)

#### Text-Mode Login

Prompt to input username and password to access command shell

Linux is able to handle many sessions at same time through virtual terminals
	How to move between them:
	- Switching in Text-Mode
		Switch between text terminals with ALT and Function key
	- Switching from Graphical Environment
		If in a GUI, must press CTRL+ALT plus needed Function key to reach text console
	- Standard Config
		Most distros provide 6 text terminals and one graphical terminal, accessible with F1 or F2
	- Return to GUI
		Press F1 or F7 (combined with CTRL+ALT) to go back to GUI

Once you login through a text terminal, usually greeted with command shell
- bash (GNU Bourne Again Shell) is most common login shell for most Linux distros
- Prompt: Shell displays text prompt to signal ready for input. Indicated by $ or #
- Execution Cycle: Type command and press enter to execute task and displays new prompt for next command
## Kernel, Init and Services

#### Linux Kernel

Once boot loader pulls kernel and initramfs into mem, kernel takes control of system. 1st priority is to transform raw hardware into a usable system

As soon kernel is active in RAM, it begins comprehensive config process to "claim" hardware.
- Memory Management
	- How to share mem between OS and apps
- Processor Setup
	- Finds and initializes available CPUs
- I/O and Storage
	- Finds and configs all attached input/output subsystems and storage devices. Ensures communication between everything to keyboard and hard drive
Also starts user space

#### /sbin/init and Services

/sbin/init is 1st process to run on system and parents all other processes

Role:
- Starts background services and apps needed
- Manages system. Only exemption is kernel processes
- Maintenance
- System Shutdown

#### Linux Startup Alternatives: Why the Industry Evolved

- Bottlenecks
- Need for speed
- Complex Maintenance

2 alternatives:
	- Upstart
		- Developed by Ubuntu in 2006. Later adopted by Fedora and RHEL 6. Now phased out
	- systemd
		- 1st adopted by Fedora in 2011. Became standard for RHEL, 7, SUSE, and Ubuntu

#### systemd Features

Advantages:
- Parallelization
- Declarative Config
- New init

systemctl command is primary tool for interacting with systemd manager.
Apache2 more common on Debian/Ubuntu; Red Hat and Fedora usually use httpd

Syntax to manage services like Apache Web Server
(In most commands, .service extension can be omitted)
1. Real-Time Service Control
	To change state of service on currently running system. 
	- $ sudo systemctl start apache2
	- $ sudo systemctl stop apache2
	- $ sudo systemctl restart apache2

2. Boot-Time Config
	Whether service should launch automatically when computer turns on.
	-  $ sudo systemctl enable apache2
	-  $ sudo systemctl disable apache2

3. Monitor System Health
	Check if service is running, view logs, see process ID (PID)
	-  $ sudo systemctl status apache2

## Understanding the Linux Filesystem

#### Common Linux Filesystem Types

Filesystem is like a library and organized like one.

Supported filesystem types on Linux (depends on hardware and use case):
- Conventional disk Filesystems
	- "Workhorses" for hard drives and SSDs
	- Ex: ext4 (most common), XFS (for large files). and Btrfs
- Flash Storage Filesystems
	- Optimized for raw flash memory, such as ubifs or yaffs
- Special Purpose Filesystems
	- Only exist in memory to provide system info such as procfs (found at /proc) or tmpfs (temporary volatile storage)
- Database Filesystems
	- Treats data more like objects and rows instead of files and folders
	- Designed for speedy search. metadata richness, and data integrity

#### Partitions and Filesystems

Partition represents a dedicated subsection of physical media like a floor in an office building
Identified in Linux as device files, such as /dev/sda1 for 1st partition on primary drive

Filesystem is logical structure that stores and accesses files in partition space
	The filing cabinets in office building analogy

"Formatting" partition means to install a filesystem to organize it, otherwise it's just going to be raw binary

- Final step is mounting, which bridges gap between partition and usable folder structure
- Linux does not use C: or D:
	- Instead, it "attaches" filesystem of a partition to a specific directory, known as a mount point
- Ex: Mount /dev/sdb1 to /home directory
	- Any file saved in /home is physically written to specific partition
	- Allows Linux to treat multiple disks and partitions as one unified tree of files

Windows treats each partition and drive as separate entities identified by a letter
Linux combines all partitions into single tree

#### The Filesystem Hierarchy Standard

Defines where files go

Key FHS top-level directories

|      Directory      | Purpose                                                                                                   |
| :-----------------: | --------------------------------------------------------------------------------------------------------- |
|          /          | Root of entire filesystem tree                                                                            |
|        /home        | Personal directory for each user (e.g., /home/student)                                                    |
|        /root        | Home directory for system superuser. Separate from /home for security                                     |
|        /etc         | System-wide config files                                                                                  |
|  /bin and /usr/bin  | Needed user-facing programs and commands (e.g., ls, cp, bash)                                             |
| /sbin and /usr/sbin | System administration programs used by root user                                                          |
|  /lib and /usr/lib  | Shared libraries required by programs in /bin and /sbin                                                   |
|        /var         | Variable data that changes during normal operation                                                        |
|        /tmp         | Temporary files created by apps                                                                           |
|        /dev         | Device files. Represents hardware                                                                         |
|        /proc        | Virtual filesystem exposing real-time info about running processes and the kernel. Nothing stored on disk |
|        /sys         | Virtual filesystem providing structured interface to kernel and hardware info                             |
|        /boot        | Files needed to start system, including kernel                                                            |
|        /run         | Runtime processes started since last boot                                                                 |
##### Removable Media
Removable media such as USB drives are also accessed through filesystem tree.
	Ex: Plugging in USB drive labeled FEDORA while username is student. USB drive can be found at /run/media/student/FEDORA/.

#### A Closer Look at the Filesystem Hierarchy

Linux is case-sensitive unlike Windows and macOS

##### /usr Directory
Why do some directories has /usr counterparts (e.g., /usr/bin, /usr/sbin)

- Directories directory under / contain only what is needed to boot system and perform basic recovery 
- Everything else lives under /usr.
- Originally stood for "Unix System Resources"
- Best understood as home of OS's general-purpose software layer

Most modern Distros removed distinction between /bin and /usr/bin and their counterparts
- If you're looking for a program or tool, look at /usr/bin first
- If software was installed manually or compiled from source, check /usr/local/bin


# Graphical Interface

#### Objectives:
- Log in and out of a graphical interface session and safely shut down the system
- Perform essential day-to-day operations using the graphical interface
- Apply desktop customization settings to create a personalized and efficient workspace
#### CLI vs. GUI
Command Line Interface (CLI):
	- More central role in daily use than Command Prompt and Powershell on Windows, and Terminal on macOS
	- Better for automation
	- More precise control

Graphical User Interface (GUI):
	- Intuitive and visual
	- Easy to understand

### How the Graphical Desktop Loads

Handled by Display Manager
	- Starts graphics system
	- Presents login screen
	- Launches desktop environment after login

- On GNOME-based systems such as Ubuntu, Fedora, and RHEL, default display manager is GDM3 (GNOME Display Manager)
- KDE-based systems use SDDM (Simple Desktop Display Manager) on modern installs
	- Older docs may use KDE as KDE's display manager; However, it has been discontinued

- Display manager depends on a display server which handles communication between hardware and graphical apps
- Historically run by X Window System, but replaced by Wayland due to security, performance, and support limitations

Command to start display manager:
	On Ubuntu and some Debian-based systems: 
	- sudo systemctl start gdm3
	On Fedora and RHEL
	- sudo systemctl start gdm

### Desktop Environment

- Desktop environment is separate and interchangeable component of Linux opposed to Windows or macOS

- Built around 2 core parts:
	- Session manager to start and maintain elements of graphical session
	- Window manager to control how windows are displayed, moved, resized, and decorated on screen

- GNOME:
	- Most common desktop environment

- KDE-Plasma:
	- More feature rich
	- More configurable

GNOME Tweaks:
- Allows interface, document, and monospace fonts to be changed
- Modify window titlebar layouts and button placement
- Change icone themes, cursor themes, and legacy (GTK) themes
- Configure keyboard behavior and keybinds
- Manage startup apps
- Install and enable GNOME Shell extensions