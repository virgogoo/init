include $(TOPDIR)/rules.mk

PKG_NAME:=mypackage
PKG_VERSION:=1.0
PKG_RELEASE:=1

include $(INCLUDE_DIR)/package.mk

define Package/mypackage
	SECTION:=utils
 	CATEGORY:=Utilities
	TITLE:=My Custom Package with init.d
endef

define Package/mypackage/description
	A simple OpenWrt package using init script and config.
endef

define Build/Compile
    # No build steps because this is just scripts/config
endef

define Package/mypackage/install
	$(INSTALL_DIR) $(1)/
	$(CP) ./files/* $(1)/
endef

$(eval $(call BuildPackage,mypackage))
