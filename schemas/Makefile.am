static_schemas = \
	org.mate.accessibility-keyboard.gschema.xml \
	org.mate.accessibility-startup.gschema.xml \
	org.mate.applications-at-mobility.gschema.xml \
	org.mate.applications-at-visual.gschema.xml \
	org.mate.applications-browser.gschema.xml \
	org.mate.applications-calculator.gschema.xml \
	org.mate.applications-messenger.gschema.xml \
	org.mate.applications-office.gschema.xml \
	org.mate.applications-terminal.gschema.xml \
	org.mate.debug.gschema.xml \
	org.mate.file-views.gschema.xml \
	org.mate.interface.gschema.xml \
	org.mate.lockdown.gschema.xml \
	org.mate.sound.gschema.xml \
	org.mate.thumbnail-cache.gschema.xml \
	org.mate.thumbnailers.gschema.xml \
	org.mate.typing-break.gschema.xml

gsettings_SCHEMAS = \
	org.mate.background.gschema.xml \
	$(static_schemas)

# Substituted here, not by configure: configure leaves @datadir@ as an
# unexpanded "${prefix}/share", which ends up in the schema default.
org.mate.background.gschema.xml: org.mate.background.gschema.xml.in Makefile
	$(AM_V_GEN) $(SED) -e 's|@datadir[@]|$(datadir)|g' $(srcdir)/$@.in > $@

@GSETTINGS_RULES@

EXTRA_DIST = \
	org.mate.background.gschema.xml.in \
	$(static_schemas) \
	meson.build

CLEANFILES = \
	*.gschema.valid \
	org.mate.background.gschema.xml
