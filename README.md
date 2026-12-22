# Auto-Mount

A Bash menu that mounts an external drive at `/mnt/external` on Ubuntu and similar Linux distributions.

> **This project is no longer developed.** Desktop Linux already mounts removable drives when you click them, and `udisksctl` does the same job from a terminal without `sudo`. Please use those instead. The script stays here for reference, and its [known problems](#known-problems) will not be fixed.

## Use udisksctl instead

`udisksctl` comes with the `udisks2` package, which Ubuntu Desktop includes.

| Task | Command |
|---|---|
| List drives, filesystems and mount points | `lsblk -f` |
| Mount a partition | `udisksctl mount -b /dev/sdb1` |
| Unmount it | `udisksctl unmount -b /dev/sdb1` |
| Power off the drive before unplugging it | `udisksctl power-off -b /dev/sdb` |

Replace `/dev/sdb1` with the partition that `lsblk -f` shows. `power-off` takes the whole drive (`/dev/sdb`), and every partition on it must be unmounted first.

The drive is mounted in a folder named after its label, usually under `/media/<user>/`. The mount command prints the exact path.

To mount drives automatically without a desktop environment, see [udiskie](https://github.com/coldfix/udiskie).

### NTFS drives that will not mount

Windows fast startup leaves NTFS drives in a hibernated state. Start Windows and shut it down fully with `shutdown /s /t 0`, or turn fast startup off with `powercfg /h off` in an administrator prompt (this also disables hibernation). Then try again.

## Known problems

- **Drives without a label are listed wrongly.** An unmounted drive with no label can be missing from the list, and a partition that is already mounted can appear as available. Check with `lsblk -f` before choosing.
- **`ntfsfix` is offered after any failed NTFS mount.** It is not a Linux version of `chkdsk`. It resets the NTFS journal, which can lose recent changes, and it could be run on your Windows system partition. Answer no and follow the steps above instead.
- **FAT drives are read-only for your user.** Their files belong to root, so copying to the drive needs `sudo`.
- **Some devices are never listed:** SD cards (`/dev/mmcblk0p1`), drives without a partition table, and unlocked encrypted volumes.
- **Only one drive can be mounted at a time**, and there is no safe power-off.
- **If no drive is found, the script exits without a message.** It also exits with status 0 when a mount fails.

## Running the script anyway

```bash
git clone https://github.com/devarashs/auto-mount.git
cd auto-mount
chmod +x auto-mount.sh
./auto-mount.sh
```

It needs `sudo` rights, `lsblk`, `mount` and `umount`, and optionally `ntfsfix`. It asks for a drive, mounts it at `/mnt/external` and opens the file manager. Run it again to unmount.

## License

This project is licensed under the [MIT License](LICENSE).
