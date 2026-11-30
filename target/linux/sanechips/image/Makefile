# SPDX-License-Identifier: GPL-2.0-only

include $(TOPDIR)/rules.mk
include $(INCLUDE_DIR)/image.mk

# cspboot only boots a kernel that starts with the 32-byte ZTE slot marker.
define Build/zte-slot-marker
	( printf '\063\063\063\063\314\314\314\314\210\210\210\210\335\335\335\335'; \
	  printf '\377\377\377\377\377\377\377\377\377\377\377\377\377\377\377\377'; \
	  cat $@ ) > $@.new
	mv $@.new $@
endef

# cspboot does not read the rootfs from a fixed place.  It starts it right
# behind the kernel: kernel start + kernel length (marker included) rounded up
# to a flash block.  The rootfs partition in the DTS (0x1080000 on the 512 MiB
# unit) assumes a kernel that fills its 0x380000 slot, like the stock one
# (0x37fdcc).  A smaller kernel moves the bootloader's rootfs start below the
# partition and the rootfs CRC check fails.  So pad the kernel to a fixed
# size: $(1) must be above (rootfs offset - 0x40000 - kernel offset) and fit
# the kernel partition.
define Build/zte-kernel-pad
	@[ $$(stat -c%s $@) -le $$(( $(1) )) ] || { \
		echo "kernel $$(stat -c%s $@) bytes does not fit $(1)"; false; }
	dd if=$@ of=$@.new bs=$$(( $(1) )) count=1 conv=sync 2>/dev/null
	mv $@.new $@
endef

# The initramfs image is started from U-Boot after a TFTP download.  U-Boot
# leaves its Ethernet running, with its packet buffers at 0x41000000 and its
# free-buffer list at 0x41800000.  A kernel unpacked at 0x40008000 lands on
# top of them, and a frame that arrives during early boot makes the buffer
# manager read kernel bytes as buffer numbers: it locks up (no RX, no TX)
# and the hardware writes packet data into the kernel.  Load the initramfs
# kernel at 0x48008000 instead (AUTO_ZRELADDR unpacks it there); the RAM
# below 0x48000000 is left unused by this RAM-only system.
define Build/uImage-ramboot
	$(if $(UIMAGE_TIME),SOURCE_DATE_EPOCH="$(UIMAGE_TIME)") \
	mkimage -A $(LINUX_KARCH) -O linux -T kernel -C none \
		-a 0x48008000 -e 0x48008000 \
		-n '$(call toupper,$(LINUX_KARCH)) $(VERSION_DIST) Linux-$(LINUX_VERSION)' \
		-d $@ $@.new
	mv $@.new $@
endef

define Device/Default
  PROFILES := Default
  DEVICE_VENDOR := ZTE
  DEVICE_DTS_DIR := ../dts
  KERNEL_LOADADDR := 0x40008000
  KERNEL_ENTRY := 0x40008000
  KERNEL_NAME := zImage
  KERNEL := kernel-bin | append-dtb | uImage none | zte-slot-marker
  KERNEL_SIZE := 3456k
  KERNEL_INITRAMFS := kernel-bin | append-dtb | uImage-ramboot
  KERNEL_INITRAMFS_SUFFIX := .uImage
endef

define Device/zte_zxhn-h3600
  DEVICE_MODEL := ZXHN H3600 / H1600
  DEVICE_DTS := zx279128s-zte-zxhn-h3600
  DEVICE_PACKAGES := kmod-mt7915e kmod-mt7915-firmware kmod-usb3 kmod-usb-dwc3
  IMAGES := sysupgrade.bin
  IMAGE/sysupgrade.bin := sysupgrade-tar | append-metadata
endef
TARGET_DEVICES += zte_zxhn-h3600

# 512 MiB flash variant (HYF4GQ4UAACBE, 256 KiB blocks, other slot layout)
define Device/zte_zxhn-h3600-512m
  DEVICE_MODEL := ZXHN H3600 / H1600 (512 MiB flash)
  DEVICE_DTS := zx279128s-zte-zxhn-h3600-512m
  KERNEL := kernel-bin | append-dtb | uImage none | zte-slot-marker | \
	zte-kernel-pad 0x37f000
  KERNEL_SIZE := 3584k
  DEVICE_PACKAGES := kmod-mt7915e kmod-mt7915-firmware kmod-usb3 kmod-usb-dwc3
  IMAGES := sysupgrade.bin
  IMAGE/sysupgrade.bin := sysupgrade-tar | append-metadata
endef
TARGET_DEVICES += zte_zxhn-h3600-512m

$(eval $(call BuildImage))
