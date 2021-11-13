## Installation
1. sudo su
2.  curl https://raw.githubusercontent.com/TuxfeatMac/pimox7/master/RPiOS64-IA-Install.sh > RPiOS64-IA-Install.sh
3. chmod +x RPiOS64-IA-Install.sh
4. ./RPiOS64-IA-Install.sh

## Known Errors:

### ln: failed to create symbolic link
 *  ln: failed to create symbolic link /boot/pve/vmlinuz: Operation not permitted
 *  ln: failed to create symbolic link /boot/pve/initrd.img: Operation not permitted

---> "OK" since the /boot dir is mounted on a Win 95 FAT32 partition witch dosen't support symbolic linux links.