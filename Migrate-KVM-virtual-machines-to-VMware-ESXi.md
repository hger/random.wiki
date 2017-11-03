Shutdown the KVM guest

convert the QCOW2 or RAW format to VMDK format

    qemu-img convert -p image.img -O vmdk image.vmdk

Upload this image to datastore

Create a new virtual machine with this disk image

There might be issues with network interface mapping, fix the network mapping at:

    /etc/udev/rules.d/70-persistent-net.rules

Migrate virtual guest in VM-ware and select Change Datastore. Next up change virtual disk format to: Thick Provision Eager Zeroed