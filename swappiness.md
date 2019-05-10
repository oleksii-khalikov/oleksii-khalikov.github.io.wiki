`sudo nano /etc/sysctl.d/swappiness.conf`

```
vm.swappiness=10
vm.vfs_cache_pressure=50
```

`sysctl -p /etc/sysctl.d/swappiness.conf`

`cat /proc/sys/vm/swappiness`