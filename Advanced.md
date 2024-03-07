# Asset Preprocessing

You might want some special handling of assets before they are packaged. When you use **Tools** -> **Easy CDN** -> **Build** or **Dry Run**, the plugin will check for certain preprocessing methods (before outputting the bundles, if building).

## IPreprocessAssetBundle

You can attach the `IPreprocessAssetBundle` interface to a [ScriptableObject](https://docs.unity3d.com/Manual/class-ScriptableObject.html) or root-level component script for a prefab.

```csharp
[ManagedAsset]
[CreateAssetMenu(
    fileName = "BirdData", 
    menuName = "ScriptableObjects/BirdData",
    order = 1)]
public class BirdData : ScriptableObject, IPreprocessAssetBundle
```

```csharp
public partial class Bird : MonoBehaviour, IPreprocessAssetBundle
```

When doing so, you must implement the `OnPreprocessAssetBundle()` method:

```csharp
public void OnPreprocessAssetBundle()
{
    Debug.Log("Hello world! I'm a bird data!");
}
```

```csharp
public void OnPreprocessAssetBundle()
{
    Debug.Log("Hello world! I am a bird.");
}
```

Typically you would use this to populate some serialized fields. For example, I might use this to get the asset bundle names for Bird prefabs and store them in BirdData.

```csharp
public void OnPreprocessAssetBundle()
{
#if UNITY_EDITOR
    Debug.Log("Hello world! I'm a bird data!");

    this.PrefabAssetBundleNames.Clear();

    string[] assetGuids = AssetDatabase.FindAssets("t: prefab");

    foreach (string guid in assetGuids) 
    { 
        string path = AssetDatabase.GUIDToAssetPath(guid);

        var go = (GameObject)AssetDatabase
            .LoadAssetAtPath(path, typeof(GameObject));

        if (!go.GetComponent<Bird>()) 
            continue;

        if (!AssetBundleManager.TryGetAssetBundleName(go, out string assetBundleName))
            continue;

        this.PrefabAssetBundleNames.Add(assetBundleName);

    }
#endif
}
```

Note the UNITY_EDITOR constant to keep this code out of runtime, as UnityEditor classes do not exist at runtime.

After this runs, EZ-CDN will automatically save the changes to this asset before packaging the AssetBundles.
