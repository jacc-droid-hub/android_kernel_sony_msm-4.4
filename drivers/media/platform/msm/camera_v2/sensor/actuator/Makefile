ccflags-y += -Idrivers/media/platform/msm/camera_v2
ccflags-y += -Idrivers/media/platform/msm/camera_v2/common
ccflags-y += -Idrivers/media/platform/msm/camera_v2/sensor/io
ccflags-y += -Idrivers/media/platform/msm/camera_v2/sensor/cci
ifeq ($(CONFIG_ARCH_SONY_GANGES),y)
obj-$(CONFIG_MSMB_CAMERA) += msm_actuator-ganges.o
else
obj-$(CONFIG_MSMB_CAMERA) += msm_actuator.o
endif
