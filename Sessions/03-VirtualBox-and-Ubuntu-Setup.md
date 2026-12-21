# VirtualBox, Hypervisor and Ubuntu Setup

**Class:** Day 3

## VirtualBox and virtualization
VirtualBox was introduced as a hypervisor tool that allows another operating system to run as a virtual machine alongside the computer's main operating system.
- **Host OS:** operating system installed directly on the physical computer.
- **Guest OS:** operating system running inside the virtual machine.
- **Hypervisor:** software that creates and manages virtual machines.
- **Virtual machine:** a software-based computer that uses resources from the host machine.

![Virtual machine architecture](../assets/virtual-machine-architecture.svg)

## Ubuntu ISO
The class used an Ubuntu ISO image as installation media. An ISO is a file containing an operating-system installation image; it is selected during VM creation or configuration and is not the same thing as the already-installed running system.

## VM setup steps discussed
1. Open VirtualBox and create a new virtual machine.
2. Select the Ubuntu ISO as installation media.
3. Allocate VM resources, including processor allocation and virtual disk capacity.
4. Continue with Ubuntu installation.

The session was largely practical and focused on getting a working Linux terminal environment ready for later exercises.

## Troubleshooting and revision
The class included help with VirtualBox installation and VM configuration problems. Installation time can vary with system resources and configuration.
- VirtualBox manages the VM.
- The host OS continues running while the guest OS runs inside the VM.
- The Ubuntu ISO is installation media.
- CPU and virtual disk resources are allocated to the VM.
