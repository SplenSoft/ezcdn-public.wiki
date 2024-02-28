# The Basics

Once you are ready to push your asset bundles to the Unity CDN, go to **Tools** -> **Easy CDN** -> **Build**.

Check the platforms you want to publish for (including your editor platform if you want to test there). This process will crate a folder called **AssetBundles** in the project root and store the built assets into subfolders divided by build environment. After that, EZ-CDN will use the Unity CLI to sync the contents of those folders with the buckets you specified in the **settings**.

If you check the **Clean Build** option, it will delete the contents of the /AssetBundles folder in the project root before building. This ensures that old assets are not re-uploaded to the server. It's recommended to do a clean build before a major version update.

Note: If you're storing this project in a git repository, it's a good idea to filter the AssetBundles folder(s) in the .gitignore. To do so, you can add the following line:

```
/[Aa]sset[Bb]undles/
```

If you want to test your live assets in the editor, uncheck the **Use Editor Assets** box in the Settings. You may want to clear your cache as well by going to **Tools** -> **Easy CDN** -> **Clear Cache**. Keep in mind that the Unity CDN may not immediately return the updated asset bundles. It may take a few minutes for the cloud to recognize and process the updates.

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