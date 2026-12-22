# SPDX-License-Identifier: GPL-2.0-only

include $(TOPDIR)/rules.mk

PKG_NAME:=rtl8232c-poe
PKG_RELEASE:=2

PKG_LICENSE:=GPL-2.0-only
PKG_FLAGS:=nonshared

include $(INCLUDE_DIR)/package.mk

define Package/rtl8232c-poe
  SECTION:=utils
  CATEGORY:=Utilities
  TITLE:=Realtek RTL8232C PoE controller support
  DEPENDS:=+i2c-tools
  PKGARCH:=all
endef

define Package/rtl8232c-poe/description
  Loads the firmware of the Realtek RTL8232C PoE PSE controller over I2C
  and controls its ports. The firmware image itself is not included. On
  the Alta Labs Route10 it is copied at first boot from the vendor
  firmware that stays on the eMMC; elsewhere it has to be provided as
  /lib/firmware/rtl8232c-pse.bin.
endef

define Package/rtl8232c-poe/conffiles
/etc/config/poe
endef

define Build/Compile
endef

define Package/rtl8232c-poe/install
	$(INSTALL_DIR) $(1)/usr/sbin $(1)/etc/init.d $(1)/etc/config
	$(INSTALL_BIN) ./files/rtl8232c-poe $(1)/usr/sbin/rtl8232c-poe
	$(INSTALL_BIN) ./files/rtl8232c-poe-getfw $(1)/usr/sbin/rtl8232c-poe-getfw
	$(INSTALL_BIN) ./files/rtl8232c-poe.init $(1)/etc/init.d/rtl8232c-poe
	$(INSTALL_CONF) ./files/poe.config $(1)/etc/config/poe
endef

$(eval $(call BuildPackage,rtl8232c-poe))
