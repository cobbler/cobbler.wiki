## Images

Most of cobbler installs are rightfully distribution based
(kernel+initrd).

This page documents several things that are not clearly
kernel+initrd based and shows you how to catalog and install them
with cobbler and koan.

Notice that booting LiveCD's does not use "cobbler image add" at
all -- see [HowToPxeAnyLiveCd](/cobbler/wiki/HowToPxeAnyLiveCd)

## I Want To Deploy A Binary Blob Like Memtest86+ To A Specific System

    cobbler image add --name=foo --file=/path/to/memtest86 --image-type=direct
    
    cobbler system add --name=bar --mac=AA:BB:CC:DD:EE:FF --image=foo

This is also mentioned at [MemTest](/cobbler/wiki/MemTest) but can
be used for other purposes for bootable images.

## I Want To Use Koan To Start a Virtualized Install from an ISO, which might not be Linux

This is described at [KoanWithIsos](/cobbler/wiki/KoanWithIsos)

## I Want To Repeatedly Clone a Virtual Image with Koan

This is described at
[KoanVirtualImageCloning](/cobbler/wiki/KoanVirtualImageCloning)

## Other Use Cases

This is all "cobbler image add" does at this moment, though other
things can be dealt with using kernel+initrd directly.