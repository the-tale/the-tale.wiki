fstab

добавляем noatime,data=writeback,nodiratime (чтобы нивелировать прогрузку IO от журналирования jbd2)

```
proc            /proc           proc    nodev,noexec,nosuid 0       0
# / was on /dev/vda1 during installation                                                                                                                                                                         
UUID=b9093cd0-38e0-4725-83b0-28da40a63219 /               ext4    errors=remount-ro,noatime,data=writeback,nodiratime 0       1
UUID=ee5adcf3-ff05-406a-a4c6-a1dc2ef3f94c swap                    swap    defaults        0 0

```