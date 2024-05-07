Easy Content Delivery Network is designed to be as simple as possible, but there are certain things you should know.

1. **[Addressables](https://docs.unity3d.com/Packages/com.unity.addressables@0.8/manual/index.html) are not natively supported.** EZ-CDN does not use Addressables by default and has not been tested with them. In fact, EZ-CDN was designed to avoid complicated things like Addressables and replace it with a much simpler API with a far easier setup.

2. **This plugin assumes it will name all of the asset bundles.** If you want to make your own asset bundles and still allow them to be packaged and uploaded by EZ-CDN, use the following naming convention: Append or include '**ezcdn_custom**' somewhere in your asset bundles' names. For example, you can name your asset bundle '**fluffybunny_ezcdn_custom**' and it will still include it in its processes. Otherwise, EZ-CDN will overwrite your existing asset bundle name.

3. **This plugin assumes one asset per asset bundle by default.** This is primarily for simplicity sake, even though it adds a small amount of overhead. If you're absolutely certain you want an asset bundle with multiple assets in it, you will need to name it with a custom name as described in caveat 2. You can still use EZ-CDN Asset Bundle Manager to download and cache the bundle, but you'll need to unpack it manually, like in the following code:

```csharp
public IEnumerator GetAssets()
{
    string name = "fluffybunnies_ezcdn_custom";

    var task = AssetBundleManager.GetAssetBundle(name);

    yield return new WaitUntil(() => task.IsCompleted);

    AssetBundle bundle = task.Result;

    UnityEngine.Object[] objs = bundle.LoadAllAssets();

    foreach (var obj in objs)
    {
        GameObject go = (GameObject)obj;
        Instantiate(go);
    }
}
```

4. EZ-CDN creates and uses some folders for some operations. It will create a folder called **/AssetBundles** in the project root directory, and it will also create **/Assets/StreamingAssets/AssetBundles** if configured to do so. If you are already using these folders for some other reason, it is _**very strongly recommended to move your files somewhere else**_ as EZ-CDN needs to regularly delete the entire contents of these folders and repopulate them.

5. If you are stripping engine code from your project (a common scenario), there is a chance that Unity will strip out code that is only used by asset bundles that are not included with a build. This can and will cause "Class not produced" errors on runtime. If this happens, you'll need to include a link.xml file in your Assets folder that tells Unity to always include certain classes. For more information, check out the [Unity Linker documentation](https://docs.unity3d.com/Manual/unity-linker.html) and [the numbered class reference to debug the errors](https://docs.unity3d.com/Manual/ClassIDReference.html).