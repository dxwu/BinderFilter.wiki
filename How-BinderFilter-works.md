Please see Section 3 of the technical report at binderfilter.org for more information.

This project can be broken up into three distinct parts: the kernel code, the middleware, and the interactive code. The Kernel code includes the hook of Android's existing Binder Kernel driver and our modification code which intercepts and processes Android IPC messages. The middleware allows user space code to communicate with our kernel module through system calls and lives on the Android device itself. Finally, the interactive part of the project provides some interface for a user to use BinderFilter. In this project, that's through the command line. Picky, an Android application which has all the functionality of the command-line tools, in addition to a simple, usable user interface, can be found at https://github.com/dxwu/picky. 

# The Kernel Module

BinderFilter is our hooking implementation of Binder. Compiled as a static kernel driver, our filter steals Binder messages and modifies them based on our IPC firewall policy. Being in the Binder allows us to have complete access to all IPC messages and gather context information directly from sensor hardware.

We hook binder.c in one [location](http://androidxref.com/kernel_3.18/xref/drivers/staging/android/binder.c#1520). At
this point in a Binder call, the driver has just validated user buffer data and copied it into kernel address space, but has yet to act on it. Here we steal the buffer and modify it in the kernel if needed. Our hook function declaration is exported with EXPORT_SYMBOL.

This hook gives our code full access to IPC message data, including buffer contents, sender and receiver UID, and any file descriptors being passed around. This is what lets us parse, log, and modify IPC message data in the kernel. We analyze Binder IPC message content examples much like network packets, for implementation of features specified in the introduction. Our blocking implementation looks at Binder message string literals and wipes buffer contents if the message and context match our firewall policy.
