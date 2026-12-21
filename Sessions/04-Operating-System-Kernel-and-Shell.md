# Operating System, Kernel, Shell and Terminal

**Class:** Day 4

## Operating-system structure
The trainer summarized the operating system as **Kernel + Libraries + CLI/GUI interface**.
- Kernel: core of the operating system.
- Libraries: supporting functions that programs can use.
- CLI: Command Line Interface.
- GUI: Graphical User Interface.

![Linux operating-system layers](../assets/linux-os-layers.svg)

## Kernel role
The kernel manages system resources and coordinates between applications and hardware. The class introduced resource allocation conceptually. Detailed process, memory and scheduling topics were identified as later learning rather than treated as fully covered here.

## Terminal vs shell vs kernel
| Component | Role |
|---|---|
| Terminal | Application/window where commands are entered |
| Shell | Program that interprets commands typed by the user |
| Kernel | Core that manages system resources and hardware interaction |

The terminal is not itself the command interpreter. The shell processes the command and communicates with the operating system.

## Bash reference
Bash was referenced in the context of the user's shell. The transcript includes this example of changing a user's login shell: `usermod -s /bin/bash`. This is recorded as an example shown in class, not as an instruction to change an account without understanding the required privileges and target user.

## Commands named
The trainer named common Linux commands learners would encounter, including ls, mkdir, cp, mv, rm and touch. The focus was understanding the environment and how commands are processed, not memorizing every option.

**Remember:** terminal = interface, shell = command interpreter, kernel = resource manager at the OS core.
