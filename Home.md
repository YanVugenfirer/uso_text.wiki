Latest USO patches:
* Kernel(the driver and changes to tap): https://github.com/daynix/linux/tree/USOv3
* Qemu: https://github.com/daynix/qemu/tree/USOv3

Host USO | Guest USO4 | Guest USO6 | Host Kernel patch | Guest driver| Guest-Host | Host-Guest | Guest-Guest
 --- | --- | --- | --- | --- | --------------- | ---------------- | -------------
on | on | on | on | on | working      | working       | working
off | off | off | on | on | segmented | segmented | segmented
on | on | off | on | on | working      | segmented | segmented
on | off | on | on | on | working      | segmented | segmented
off | on | on | on | on | segmented | working      | segmented
on | on | on | on | off | segmented | segmented | segmented
on | on | on | off | on | not working | segmented | not working

To enable USO, additional properties are required for virtio-net:
```
,hostuso=on,guestuso4=on,guestuso6=on
```

by default HostUSO(aka, Guest to Host) is disabled on guests.
GuestUSO4/6 are enabled
with guest gro.
ethtools commands on the guest:
```
# ethtool -K eth0 tx-udp-segmentation on # enable HostUSO
...

# ethtool -K eth0 tx-udp-segmentation rx-gro-hw off # disable
GuestUSO(and other gro features)
```

Note: it's required to enable both GuestUSO4 and GuestUSO6 to be
enabled to GuestUSO works.

It was tested on two Linux guests with tap devices bound in one bridge.

Known issue: need to add check for TunUSO before Virtio USO features
propagating. So cases with non-patched tun devices may work with
segmentation.