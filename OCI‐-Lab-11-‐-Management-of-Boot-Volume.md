# **Introduction to Boot Volume**

In Oracle Cloud Infrastructure (OCI), a Boot Volume is a block storage volume that contains the operating system and other files required to start an instance. When we create a Compute Instance, OCI automatically creates and attaches a boot volume to it. The boot volume is used to boot the operating system of the instance. Boot volumes can be managed independently from the Compute Instance, which provides flexibility for backup, restoration, cloning, resizing, and migration.

A Boot Volume is a persistent block storage device that contains:

- Operating System
- System files
- Boot files
- Installed software
- System configurations

Let's understand with a simple drawing:

<img width="1448" height="1086" alt="image" src="https://github.com/user-attachments/assets/23c34095-117b-4231-ace3-f858320a5a1c" />

The boot volume remains available even when the Instance is stopped.