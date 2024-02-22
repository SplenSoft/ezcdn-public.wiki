# The Basics

The most basic usage of EZ-CDN is making a call to the Asset Bundle Manager to get an object.

### AssetBundleReference and AssetBundleManager

```csharp
[AssetBundleReference(typeof(GameObject), "Prefab")]
public string AssetBundleName;

private IEnumerator Start()
{
    var task = AssetBundleManager.GetAsset<GameObject>(AssetBundleName);

    yield return new WaitUntil(() => task.IsCompleted);

    Instantiate(task.Result);
}
```

Notice the `AssetBundleReference` attribute on the first line. This does some magic to turn that `AssetBundleName` string field into a normal field of the specified type in the editor. Therefore, you treat the reference like a normal field when programming. Nice!

![image](https://github.com/SplenSoft/ezcdn-public/assets/4369778/502cf91a-5ca8-4765-9bfd-502a0f4b92fa)

Yep, that looks like a normal GameObject field to the average user. In reality, it only stores (and generates if needed) the asset's asset bundle name so that the asset will not be included in the build.

### Failure Handling

Let's do that basic example again, but this time with some simple failure handling.

```csharp
private IEnumerator Start()
{
    bool isFailure = false;
    var task = AssetBundleManager.GetAsset<GameObject>(
        AssetBundleName,
        onFailure: result => isFailure = true
    );

    yield return new WaitUntil(() => task.IsCompleted);

    if (isFailure)
    {
        UI.ShowNotification("There's no internet! Connect and try again.");
        return;
    }
    Instantiate(task.Result);
}
```

You could do whatever you want on a failure. In the above example, we show some notification to the user with a custom UI script.

### Progress Tracking

What if this is a really important prefab that needs a loading screen?

```csharp
public Image LoadingBar;
public GameObject LoadingScreen;

private IEnumerator Start()
{
    var progress = new Progress<AssetRetrievalProgress>();
    progress.ProgressChanged += (_, prog) =>
    {
        LoadingBar.fillAmount = prog.Progress;

        if (prog.Status == AssetRetrievalStatus.Done)
        {
            LoadingScreen.SetActive(false);
        }
    };

    bool isFailure = false;
    var task = AssetBundleManager.GetAsset<GameObject>(
        AssetBundleName,
        onFailure: result => isFailure = true,
        progress: progress
    );

    yield return new WaitUntil(() => task.IsCompleted);

    if (isFailure)
    {
        UI.ShowNotification("There's no internet! Connect and try again.");
        return;
    }
    Instantiate(task.Result);
}
```
The progress will automatically fill the loading bar as the bundle downloads and is unpacked.

Now we have a very robust handling of this asset bundle. Very nice!

# Asynchronous Design

The general design flow of using EZ-CDN is as follows:

![image](https://github.com/SplenSoft/ezcdn-public/assets/4369778/42ad9133-7b66-4f97-bd29-d8ff5ba2ce95)

The biggest takeaway from the above image is the concept of an **_asynchronous workflow_**: Assets are downloaded in the background while _**something else**_ happens in the foreground. Sometimes the "something else" is a loading screen, in the case of downloading scenes or essential assets that are required to progress. 

Sometimes the "something else" is just normal gameplay. For example, maybe your game ships with lower quality textures to start and downloads higher quality textures during the gameplay, allowing the user to get to play time faster while assets download in the background.

Or perhaps your game could ship with the "Level 1" scene included with the build, but it downloads additional levels (and their dependencies) slowly in the background, so they are ready to load by the time the player is ready to progress to a new scene.

Even more commonly, you could use EZ-CDN exclusively to manage additional, optional downloadable content, such as cosmetic enhancements or bonus levels, so the user doesn't have to download them to enjoy the base experience.


# Events and Tasks

There are two common ways to approach the concept of asynchronous workflow.

## Events

_**Events**_ are occurrences in the code that you can listen to (called subscribing). Button presses, for example, are a commonly used Unity event.
The EZ-CDN **Requester** components have events that fire when asset downloads complete (or fail) and when download progress updates (for loading bars).

Consider this _**Asset Requester**_ game object in a sample scene:

![image](https://github.com/SplenSoft/ezcdn-public/assets/4369778/850a80a1-a2e8-4160-9275-7d088f28b911)

The prefab 'Bird' will be handled automatically by EZ-CDN and deployed to Unity Cloud Content Delivery when you use **SplenSoft** -> **Asset Bundles** -> **Build** in the editor. (When testing in the editor, by default, it will pull the asset from the editor's Asset Database. To test the CDN in the editor, disable the 'Use Editor Assets' checkbox in the settings.)

Notice how two of the events have been assigned listeners in the editor, `InstantiateBird` and `OnAssetRetrievalFailure`. Those listeners are in the following script: 

```csharp
using SplenSoft.AssetBundles;
using System.Collections;
using UnityEngine;
using UnityEngine.Networking;

public class SampleEventWorkflow : MonoBehaviour
{
    private IEnumerator Start()
    {
        // This launches an asynchronous request.
        // Since we subscribed to the two result events in the editor,
        // we will know when its done downloading
        yield return new WaitUntil(() => AssetBundleManager.Initialized);
        GetComponent<AssetRequester>().GetAsset<GameObject>();
    }

    // Called automatically by the OnRetrievalSuccess event.
    // We subscribed to the event in the editor
    public void InstantiateBird()
    {
        var prefab = (GameObject)GetComponent<AssetRequester>().Asset;

        // Time to fly, bird!
        Instantiate(prefab);
    }

    // Called automatically by the OnRetrievalFailed event.
    // We subscribed to the event in the editor
    public void OnAssetRetrievalFailure(long responseCode)
    {
        string assetBundleName = GetComponent<AssetRequester>().AssetBundleName;

        if (AssetBundleManager
            .TryGetAssetRetrievalResult(assetBundleName, out var res))
        {
            if (res.Result == UnityWebRequest.Result.ConnectionError)
            {
                // no internet connection? Display a message to the user
            }
            else if (res.Result == UnityWebRequest.Result.ProtocolError) 
            {
                // malformed request. Time to troubleshoot
                Debug.LogError(
                    $"Asset request failed for {assetBundleName} " +
                    $"with response code {responseCode}"
                );
            }
        }
        else
        {
            // Something else went wrong
            Debug.LogError($"Asset request failed. Check the console " +
                "or enable Debug in the settings");
        }
    }
}
```

## Tasks

Let's do the same thing again: This time, with a Task-based workflow.

![image](https://github.com/SplenSoft/ezcdn-public/assets/4369778/6c092236-8894-48b5-8d2f-37a29243a7bc)

This time, there's no need to subscribe to the events in the editor.

Instead, the code will handle all the work:

```csharp
using SplenSoft.AssetBundles;
using System.Collections;
using UnityEngine;
using UnityEngine.Networking;

public class SampleTaskWorkflow : MonoBehaviour
{
    private IEnumerator Start()
    {
        yield return new WaitUntil(() => AssetBundleManager.Initialized);

        // This launches an asynchronous request, but 
        // now we've stored the task as a variable.
        var task = GetComponent<AssetRequester>().GetAsset<GameObject>();

        // Now we can wait until the task 
        // is done getting the asset
        yield return new WaitUntil(() => task.IsCompleted);

        // Then we can handle the asset by 
        // polling the Asset Bundle Manager
        if (AssetIsValid())
        {
            // Time to fly, bird!
            Instantiate(task.Result);
        }
    }

    public bool AssetIsValid()
    {
        string assetBundleName = GetComponent<AssetRequester>().AssetBundleName;

        if (AssetBundleManager
            .TryGetAssetRetrievalResult(assetBundleName, out var res))
        {
            if (res.Result == UnityWebRequest.Result.ConnectionError)
            {
                // no internet connection? Display a message to the user
            }
            else if (res.Result == UnityWebRequest.Result.ProtocolError)
            {
                // malformed request. Time to troubleshoot
                Debug.LogError(
                    $"Asset request failed for {assetBundleName} " +
                    $"with response code {res.ResponseCode}"
                );
            }

            return res.Result == UnityWebRequest.Result.Success;
        }
        else
        {
            // Something else went wrong
            Debug.LogError($"Asset request failed. Check the console " +
                "or enable Debug in the settings");

            return false;
        }
    }
}
```

# Asset management

In advanced use cases, you might need to have more granular control over the assets. With EZ-CDN, assets are automatically catalogued and can be managed by making a call to `AssetBundleManager.TryGetAssetBundleData(string bundleName, out AssetBundleData data)`.

## Flushing assets

There are some situations in which you may want to remove some cached assets and bundles from memory. To do so, get the asset's data using `AssetBundleManager.TryGetAssetBundleData` and then call the `Flush()` method. This will unload the asset from memory, so the next time you want to retrieve that asset with `AssetBundleManager.GetAsset`, it will download it or retrieve it from the cache.

[AssetBundleData API Reference](https://splensoft.com/ezcdn/api-ref/class_splen_soft_1_1_asset_bundles_1_1_asset_bundle_data.html)

[AssetBundleManager API Reference](https://splensoft.com/ezcdn/api-ref/class_splen_soft_1_1_asset_bundles_1_1_asset_bundle_manager.html)

## Common Practices

1. Instead of including all of your scenes in your build output, use our built-in SceneRequester component to fetch scenes on demand and automatically load them. This is by far the easiest way to save space in your final build and easily cache/reuse assets seamlessly between scenes (as long as everything is prefabbed)

2. Only include a "loader" scene in your build to download and cache all assets on a first-time run. This is good for getting around [low app size rules, such as on the Google Play Store](https://support.google.com/googleplay/android-developer/answer/9859152?hl=en#zippy=%2Cmaximum-size-limit)