## Disable disk/page cache so that it will do a disk write directly

### cmd
```hdparm -W 0 /dev/sda```

https://unix.stackexchange.com/questions/34449/how-to-deliberately-fragment-a-file


### links

[SO1](https://stackoverflow.com/questions/20215516/disabling-disk-cache-in-linux) 
[SO2](https://stackoverflow.com/questions/33192166/write-system-call-c-hdd-sequential-or-random-access)
[SO3](https://unix.stackexchange.com/questions/30286/can-i-configure-my-linux-system-for-more-aggressive-file-system-caching)

