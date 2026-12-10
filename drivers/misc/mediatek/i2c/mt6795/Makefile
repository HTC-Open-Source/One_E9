include $(srctree)/drivers/misc/mediatek/Makefile.custom

obj-$(CONFIG_MTK_I2C) := i2c.o i2c_common.o

ifeq ($(CONFIG_ARCH_MTK_PROJECT),"a53ml")
ccflags-y += -DA53ML_CAMERA=1
endif
