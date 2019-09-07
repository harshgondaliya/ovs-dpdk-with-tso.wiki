These steps show how to create a Virtual Machine using KVM-QEMU:

1. In the Ubuntu terminal, type the command `virt-manager` to start the Virtual Machine Monitor GUI.
   
   `root@SDCLAB04:/usr/local/src/ovs-dpdk-with-tso# virt-manager`
  
2. The Virtual Machine Monitor GUI will appear on the screen. Click on the `Create New Virtual Machine` icon.  
   <img src="https://github.com/harshgondaliya/ovs-dpdk-with-tso/blob/master/kvm-images/kvm1.png" width="409" height="200">
3. Select local installation media option and click the `forward` button.

   <img src="https://github.com/harshgondaliya/ovs-dpdk-with-tso/blob/master/kvm-images/kvm2.png" width="309" height="290">

4. Browse & Select the Ubuntu disk image file from the host PC. Click on the `forward` button.  

   <img src="https://github.com/harshgondaliya/ovs-dpdk-with-tso/blob/master/kvm-images/kvm5.png" width="336" height="293">

5. Allocate the required amount of memory and processors.  

   <img src="https://github.com/harshgondaliya/ovs-dpdk-with-tso/blob/master/kvm-images/kvm6.png" width="274" height="284">

6. Allocate the required amount of hard disk space.  

   <img src="https://github.com/harshgondaliya/ovs-dpdk-with-tso/blob/master/kvm-images/kvm7.png" width="268" height="287">

7. Give suitable name to the virtual machine and click `Finish`.  

   <img src="https://github.com/harshgondaliya/ovs-dpdk-with-tso/blob/master/kvm-images/kvm8.png" width="281" height="289">

8. A new VM with the given name will start.

   <img src="https://github.com/harshgondaliya/ovs-dpdk-with-tso/blob/master/kvm-images/kvm9.png" width="356" height="310">  

   **Now move on the steps at [Confiure VMs using libvirt](https://github.com/harshgondaliya/ovs-dpdk-with-tso/wiki/Configure-VMs-using-libvirt) page**.


