### dummy_hcd
1. Open ```/usr/src/linux-$(uname -r)/drivers/usb/gadget/udc/dummy_hcd.c```.
2. Could find pre-defined ```MAX_NUM_UDC``` as below.  
![max_num_udc](https://user-images.githubusercontent.com/17706039/69594277-2cdebb80-103f-11ea-9515-b80a4e552bf4.png)
3. Change its value as you want.
4. Recompile module then install it.
  
### usb_f_hid
1. Open ```/usr/src/linux-$(uname -r)/drivers/usb/gadget/function/f_hid.c```.
2. Could find pre-defined ```HIDG_MINORS``` as below.  
![max_num_hid](https://user-images.githubusercontent.com/17706039/69594642-53512680-1040-11ea-9d22-45dc03d953d7.png)
3. Change its value as you want.
4. Recompile modules at ```/usr/src/linux-$(uname -r)/drivers/usb/gadget``` then install them.