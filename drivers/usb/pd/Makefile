#
# Makefile for USB Power Delivery drivers
#

ifeq ($(CONFIG_ARCH_SONY_GANGES),y)
obj-$(CONFIG_USB_PD_POLICY)	+= policy_engine-ganges.o
else
obj-$(CONFIG_USB_PD_POLICY)	+= policy_engine.o
endif
obj-$(CONFIG_QPNP_USB_PDPHY)	+= qpnp-pdphy.o
