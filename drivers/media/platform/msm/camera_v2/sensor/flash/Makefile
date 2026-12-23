ccflags-y += -Idrivers/media/platform/msm/camera_v2/sensor/cci
ccflags-y += -Idrivers/media/platform/msm/camera_v2
ccflags-y += -Idrivers/media/platform/msm/camera_v2/common
ccflags-y += -Idrivers/media/platform/msm/camera_v2/sensor/io
ifeq ($(CONFIG_ARCH_SONY_GANGES),y)
obj-$(CONFIG_MSMB_CAMERA) += msm_flash-ganges.o
else
obj-$(CONFIG_MSMB_CAMERA) += msm_flash.o
endif
