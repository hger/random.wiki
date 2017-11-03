Add as much space as you need to volume group that contains swap

    swapoff -v /dev/vg_root/lv_swap
    lvextend -l +100%FREE /dev/vg_root/lv_swap
    mkswap -f /dev/vg_root/lv_swap
    swapon -v /dev/vg_root/lv_swap