Since 3.0.0 the sponsorpay module supports automatically configuring providers once they have been correctly set up in the plugin.

If you have not built devkit plugins before you may want to look at the docs for native plugins to understand how things like manifest.xml and manifest.xsl are used to inject info into AndroidManifest.xml. This plugin is more complicated than a standard plugin because it creates the /android and /ios folders dynamically at build time instead of already existing (so your game only has to include the files for providers you intend to use).

Look over some of the other providers first to get a feel for how things look and work. In general, the sponsorpay plugin handles providers like this (provider is an ad provider integrated with sponsorpay, platform is the build target, ie: android or ios):

Read the list of providers for the target platform from the `manifest.addons.sponsorpay.<platform>.providers` list.
Read `src/adapters.config` from the application. This is where your fyber configuration goes.
Build the `adapters.config` and `adapters.info` by taking just the active providers from the manifest (how to identify each adapter is defined in build/providers/info.json).
For every provider:
Android - read build/providers/<provider>/<platform> files for injecting into the manifest.xml (xmlManifest.xml, xmlActivity.xml, xmlApplication.xml) and manifest.xsl (xslKeys.xsl, xslTemplates.xsl) and merge them into the base manifest.xml and manifest.xsl files.
read config.json and merge with all other provider config.json
copy everything in build/providers/<provider>/<platform>/files to the platform folder


## Examples
These are walkthroughs of the integration process that should serve as rough guides if you want to integrate a new provider.
- [AppLovin](https://github.com/gameclosure/sponsorpay/wiki/Integrating-AppLovin-for-AutoConfig)
- [AdColony](https://github.com/gameclosure/sponsorpay/wiki/Integrating-AdColony-for-AutoConfig)