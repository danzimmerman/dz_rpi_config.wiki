If we have created a SD card disk image file we might want to inspect or modify it. I do this a lot with Raspberry Pi images.

See https://imgur.com/gallery/mounting-raspberry-pi-disk-image-under-wsl-2-xO3UXVh

```
partx --show /mnt/c/rpi_disk_images/rpi_bookworm_preempt_rt_2024-12-07.img
```

```
NR   START      END  SECTORS  SIZE NAME UUID
 1    8192  1056767  1048576  512M      924427a4-01
 2 1056768 60735487 59678720 28.5G      924427a4-02
```

```
user@komputer:~$ bc
bc 1.07.1
Copyright 1991-1994, 1997, 1998, 2000, 2004, 2006, 2008, 2012-2017 Free Software Foundation, Inc.
This is free software with ABSOLUTELY NO WARRANTY.
For details type `warranty'.
1056768*512
541065216
```

```
sudo mkdir /mnt/pi_img
sudo mount -v -o offset=541065216 /mnt/c/rpi_disk_images/rpi_bookworm_preempt_rt_2024-12-07.img /mnt/pi_img
```

Then you can navigate around `/mnt/pi_img`

To unmount

```
sudo umount /mnt/pi_img
```
