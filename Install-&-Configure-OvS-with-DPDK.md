## Steps
1. Change to the patched-ovs directory within the ovs-dpdk-with-tso parent directory.  
   ```
   root@SDCLAB04:/usr/local/src/ovs-dpdk-with-tso# cd patched-ovs/
   root@SDCLAB04:/usr/local/src/ovs-dpdk-with-tso/patched-ovs# 
   ```
2. Disable Apparmor profile for libvirtd to avoid further problems in using vhostuser port. Changes will only reflect after a reboot (Step 5).
   ```
   root@SDCLAB04:/usr/local/src/ovs-dpdk-with-tso# sudo ln -s /etc/apparmor.d/usr.sbin.libvirtd /etc/apparmor.d/disable/usr.sbin.libvirtd
   ```
3. In /etc/libvirt/qemu.conf add/edit the following lines uncomment/add these lines:
   ```
   user = "root"
   group = "root"
   ```
4. Though Grub settings, change the default Hugepagesize to 1GB. Also, set Intel I/O Memory Management parameters as stated below.
root@SDCLAB04:/usr/local/src/ovs-dpdk-with-tso# gedit /etc/default/grub 
GRUB_CMDLINE_LINUX_DEFAULT="default_hugepagesz=1G iommu=pt intel_iommu=on"

5. Now reboot the machine.
root@SDCLAB04:/usr/local/src/ovs-dpdk-with-tso# reboot

6. After reboot, allocate the required number of Hugepages and mount them as a file system.
root@SDCLAB04:/usr/local/src/ovs-dpdk-with-tso# echo 6 > /proc/sys/vm/nr_hugepages
root@SDCLAB04:/usr/local/src/ovs-dpdk-with-tso# mount -t hugetlbfs -o pagesize=1G none /dev/hugepages

7. Restart the libvirtd service
root@SDCLAB04:/usr/local/src/ovs-dpdk-with-tso# systemctl restart libvirtd.service

