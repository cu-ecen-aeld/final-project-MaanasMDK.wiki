# Description
This page helps you integrate a GPIO Device Driver using syscalls into your Yocto build and test it out by controlling an LED.

# Links to Implementation
1. [GPIO open source repository](https://github.com/Embetronicx/Tutorials/tree/master/Linux/Device_Driver/GPIO-in-Linux-Device-Driver)
2. [Forked local repository](https://github.com/MaanasMDK/RPI_GPIO_Driver/tree/master/Linux/Device_Driver/GPIO-in-Linux-Device-Driver)
3. [Load script for driver](https://github.com/MaanasMDK/RPI_GPIO_Driver/blob/master/Linux/Device_Driver/GPIO-in-Linux-Device-Driver/aesdgpio_load)
4. [Unload script for driver](https://github.com/MaanasMDK/RPI_GPIO_Driver/blob/master/Linux/Device_Driver/GPIO-in-Linux-Device-Driver/aesdgpio_unload)
5. [Recipe for GPIO driver](https://github.com/cu-ecen-aeld/final-project-MaanasMDK/blob/main/meta-aesd/recipes-gpio/gpio/gpio_git.bb)

# Steps to setup the driver repository
1. Fork from the driver repository from [here](https://github.com/Embetronicx/Tutorials/tree/master/Linux/Device_Driver/GPIO-in-Linux-Device-Driver).

2. Add the required customization to the code or add scripts to load/unload.
The makefile to compile the aesdgpio.ko file is as follows.
```
# Example makefile from scull and reused from Assignment 8.
# Comment/uncomment the following line to disable/enable debugging
#DEBUG = y

# Add your debugging flag (or not) to CFLAGS
ifeq ($(DEBUG),y)
  DEBFLAGS = -O -g -DSCULL_DEBUG # "-O" is needed to expand inlines
else
  DEBFLAGS = -O2
endif

EXTRA_CFLAGS += $(DEBFLAGS)

ifneq ($(KERNELRELEASE),)
# call from kernel build system
obj-m	:= aesdgpio.o
aesdgpio-y := main.o
else

KERNELDIR ?= /lib/modules/$(shell uname -r)/build
PWD       := $(shell pwd)

modules:
	$(MAKE) -C $(KERNELDIR) M=$(PWD) modules

endif

clean:
	rm -rf *.o *~ core .depend .*.cmd *.ko *.mod.c .tmp_versions
```
3. Look at the load and unload scripts from the links in implementation if needed.

4. Create a recipe linked to the forked repository and build your Yocto image with this recipe.

# Testing GPIO driver on the target

1. Load the driver using insmod.
```
insmod /lib/modules/5.15.34-v8/aesdgpio.ko
```
2. Check if driver is loaded using lsmod
<img width="768" alt="image" src="https://user-images.githubusercontent.com/89494511/235792333-5bc4ce70-37fa-47ea-96ff-b743bb3ee5e0.png">

3. Turn the GPIO on/off to control the LED.
```
echo 1 > /dev/ext_device
echo 0 > /dev/ext_device
```
 
## A small demonstration of GPIO driver
https://user-images.githubusercontent.com/89494511/235794104-82c22e6c-1915-47c6-a997-4c25bc9b14fe.MOV

# References
https://embetronicx.com/tutorials/linux/device-drivers/gpio-driver-basic-using-raspberry-pi/


