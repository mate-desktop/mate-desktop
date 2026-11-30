NULL =

protocoldir = $(datadir)/mate-wayland-protocols
dist_protocol_DATA = \
	mate-appmenu-v1.xml \
	mate-input-device-v1.xml \
	mate-output-v1.xml \
	mate-session-manager-v1.xml \
	$(NULL)

pkgconfigdir = $(datadir)/pkgconfig
pkgconfig_DATA = mate-wayland-protocols.pc

EXTRA_DIST = \
	meson.build \
	external/wlr-output-management-unstable-v1.xml \
	mate-wayland-protocols.pc.in \
	$(NULL)
