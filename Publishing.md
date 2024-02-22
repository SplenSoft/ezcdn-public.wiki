# The Basics



# Version Control

Asset bundles don't contain any code. They only contain serialized data that can be read by Unity.

However, asset bundles can be affected by some things, making them no longer backwards compatible with new app versions.

## Breaking Changes

This is a non-exhaustive list of some common things that would cause breaking changes.

### Script changes

These changes that would affect prefab asset bundles that have a script attached to them.

1. New fields are added to the script, and your new app code would expect them to not be default or null
2. A field's name stays the same, but the Type changes

### Other breaking changes

1. An animator gets new states or variables, and that animator (or any overrides) are included with an asset bundle (or referenced as a dependency in a prefab asset bundle)
2. A non-asset-bundle prefab's structure changes dramatically, and variants of that prefab _are_ asset bundles

The best way to discover if changes to your app would break your asset bundles is to publish a test version of your app without incrementing the asset bundle version in the EZ-CDN settings. If everything passes QA, you should be good to go. If you get errors or things are not working as expected, it's probably time to change the version number.

![image](https://github.com/SplenSoft/ezcdn-public/assets/4369778/de78ca33-0dbe-4ac1-94af-e9961d15e21c)

Simply open the settings at SplenSoft -> Asset Bundles -> Settings and increment the `Version` field, then go to SplenSoft -> Asset Bundles -> Build and build a new version for all platforms that are getting a new app release. When you publish the new version of your app, it will automatically only download the asset bundles that were published under that version.