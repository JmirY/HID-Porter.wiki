1. Move to kernel source directory then launch menuconfig  
```shell
$ cd /usr/src/linux-$(uname -r)
$ sudo make menuconfig
```
2. Device Drivers > USB support > USB Gadget Support
  
![configfs](https://user-images.githubusercontent.com/17706039/69593140-a5dc1400-103b-11ea-89c8-8c33e9c48d22.png) 
  
Include < Function filesystem >.  
  
3. Device Drivers > USB support > USB Gadget Support > USB Peripheral Controller
  
![dummy](https://user-images.githubusercontent.com/17706039/69593784-9958bb00-103d-11ea-93d5-6faf1eeb6d97.png)
  
Include < Dummy HCD (DEVELOPMENT) >  
  
4. Rebuild kernel