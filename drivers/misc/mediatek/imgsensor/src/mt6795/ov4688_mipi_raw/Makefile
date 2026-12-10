include $(srctree)/drivers/misc/mediatek/Makefile.custom
obj-y += ov4688mipiraw_Sensor.o

ifeq ($(CONFIG_ARCH_MTK_PROJECT),"a53ml")
ccflags-y += -DA53ML_CAMERA=1
endif
