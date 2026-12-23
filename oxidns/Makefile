include $(TOPDIR)/rules.mk

PKG_NAME:=oxidns
PKG_VERSION:=1.7.1
PKG_RELEASE:=4

PKG_SOURCE:=$(PKG_NAME)-$(PKG_VERSION).tar.gz
PKG_SOURCE_URL:=https://codeload.github.com/svenshi/oxidns/tar.gz/v$(PKG_VERSION)?
PKG_HASH:=85af6c07276a51b945a3201cfd53053078cdb66a521c7fe3de459b7fb005d146

PKG_LICENSE:=GPL-3.0-or-later
PKG_LICENSE_FILES:=LICENSE
PKG_MAINTAINER:=Sven Shi <isvenshi@gmail.com>

PKG_CONFIG_DEPENDS:=CONFIG_PACKAGE_oxidns-webui
PKG_BUILD_DEPENDS:=PACKAGE_oxidns-webui:node/host
PKG_BUILD_PARALLEL:=1

ifneq ($(wildcard $(INCLUDE_DIR)/rust-package.mk),)
  RUST_MK_DIR:=$(INCLUDE_DIR)
else
  RUST_MK_DIR:=$(TOPDIR)/feeds/packages/lang/rust
  PKG_BUILD_DEPENDS+=rust/host
endif

include $(INCLUDE_DIR)/package.mk
include $(RUST_MK_DIR)/rust-package.mk

define Package/oxidns
  SECTION:=net
  CATEGORY:=Network
  SUBMENU:=IP Addresses and Names
  TITLE:=OxiDNS - High-performance DNS Engine
  DESCRIPTION:=A high-performance, programmable DNS engine in Rust with flexible pipeline-based routing
  DEPENDS:=+ca-bundle
  URL:=https://github.com/svenshi/oxidns
endef

define Package/oxidns-webui
  $(call Package/oxidns/Default)
  SECTION:=net
  CATEGORY:=Network
  SUBMENU:=IP Addresses and Names
  TITLE+= oxidns webui
  DESCRIPTION:=A webui for oxidns server.
  DEPENDS:=+oxidns
endef

define Package/oxidns/conffiles
/etc/oxidns/config.yaml
endef

define Build/Prepare
	$(call Build/Prepare/Default)
	
ifneq ($(CONFIG_PACKAGE_oxidns-webui),)
	(cd $(PKG_BUILD_DIR)/webui && \
		npx -y pnpm install --ignore-scripts && \
		npx -y pnpm build)
endif
endef

define Build/Compile
	$(call Build/Compile/Cargo,,--features full)
endef

define Package/oxidns/install
	$(INSTALL_DIR) $(1)/usr/bin
	$(INSTALL_BIN) $(PKG_BUILD_DIR)/target/$(RUSTC_TARGET_ARCH)/release/oxidns $(1)/usr/bin/
	
	$(INSTALL_DIR) $(1)/etc/oxidns
	$(INSTALL_CONF) ./files/config.yaml $(1)/etc/oxidns/config.yaml
endef

define Package/oxidns-webui/install
	$(INSTALL_DIR) $(1)/usr/share/oxidns
	$(CP) $(PKG_BUILD_DIR)/webui/out $(1)/usr/share/oxidns/webui
endef

$(eval $(call BuildPackage,oxidns))
$(eval $(call BuildPackage,oxidns-webui))