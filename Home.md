# Welcome to the Unix-and-Shell-Programming-16CS33 wiki!

# User Command :- mknod

# Options :- -b, -c, -u, -p

# Purpose :- Creates a special file

# Description :-
## The mknod command makes a directory entry and corresponding i-node for a special file . The first parameter is the name of the name entry device. Select a name that is descriptive of the device . The mknod command has two forms that have different flags.

## The first form of the mknod command can only be executed by root or a member of the system group. In the first form, the b or c flag is used. The b flag indicates the special file is a block-oriented device (disk, diskette, or tape). The c flag indicates the special file is a character-oriented device (other devices). 

## The last two parameters of the first form are numbers specifying the Major device, which helps the operating system find the device driver code, and the Minor device, that is the unit drive or line number, which may be either decimal or octal. The major and minor numbers for a device are assigned by the device's configure method and are kept in the CuDvDr class in ODM. 

## It is important that the major and minor numbers be defined in this object class to ensure consistency of device definitions through the system.

## In the second form of the mknod command, the p flag is used to create FIFOs (named pipelines).

[CLICK HERE TO VIEW THE OPTIONS PAGE](https://github.com/nishaspuri8/Unix-and-Shell-Programming-16CS33/wiki/Options)

