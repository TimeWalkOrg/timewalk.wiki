# Overview

[AssetBundles](https://docs.unity3d.com/Manual/AssetBundlesIntro.html) are packages of Unity assets (models, textures, scripts, etc) that are portable between projects (ie. built/exported from one project and imported into another). Bundles can be imported within the editor, at build time, or even [downloaded dynamically via script](https://docs.unity3d.com/500/Documentation/Manual/DownloadingAssetBundles.html).

# AssetBundle Pros
1. AssetBundles provide a mechanism for supporting parallel development of the platform, locations, and models.
1. They allow for the use of third-party assets in an open source project, since assets can be loaded dynamically.
1. They reduce the size of platform builds, since asset bundles can be loaded dynamically.

# AssetBundle Cons

## Runtime Complexity
AssetBundles add significant complexities to the runtime since bundles need to be downloaded and loaded before they can be depended on within a scene. Further, Unity doesn't provide built-in solutions for handling this use case, so the downloading, caching, unloading of bundles needs to be handled in script. (Are there standard 3rd party solutions for this?)

Further, any AssetBundles loaded at runtime need to be publicly accessible, which adds additional complexity and (minor) cost to the deployment.

## Workflow Complexity

# Links

https://docs.unity3d.com/ScriptReference/Networking.DownloadHandlerAssetBundle.html