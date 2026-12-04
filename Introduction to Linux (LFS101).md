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

