### Singe Node vQFX Bringup

ssh root@5b11s5-node3.englab.juniper.net
 
root@5b11s5-node3:/var/lib/libvirt/images
 
copy the RE image & cosim image   to  /var/lib/libvirt/images (your server)
 
 vqfx_sw_01-re.img
 vqfx_cosim_01.img
 
copy the  vm .xml files   to  /var/lib/libvirt/images (your server)
 
  vqfx_sw_01-re.xml
  vqfx_cosim_01.xml
 

Commands to be run from  KVM :
 
 
#  create  private bridge for cosim & RE
 
brctl addbr  br_cosim_01
 
brctl stp br_cosim_01 on
 
brctl show
 
# spawm  RE  VM.
 
cd /var/lib/libvirt/images
 
virsh create vqfx_sw_01-re.xml
 
#  check whether vqfx VM is up





virsh list
 
# spawn  cosim VM
 
virsh  create vqfx_cosim_01.xml
 
# need to  br_cosim_01 bridge up
 
ifconfig br_cosim_01 up
 
# check whether cosim VM is up
 
virsh list
 
# wait for  180 secs.  Login to RE and check for  fpc status
 
 




### vQFX & Control Node Bringup





### 2 vQFX connected on back to back

