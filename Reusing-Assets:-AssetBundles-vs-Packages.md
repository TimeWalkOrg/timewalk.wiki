---
# TLDR
* AssetBundles are portable and useful for dynamic loading, but Unity doesn't provide good infrastructure for them out-of-the-box and they can't support script assets.
* Asset Packages can support scripts but they can't be used for dynamic loading, and eventhough they support scripts, Cloud Builds will not compile them appropriately if they are loaded in a pre-build step (one-shot compile step).
* It doesn't seem like we can leverage Unity Cloud builds since they don't support scripts that aren't pre-compiled or checked into the project, and we need the ability to support scripts specific to each component of our architecture (platform, locations, models).
---

# Overview

[AssetBundles](https://docs.unity3d.com/Manual/AssetBundlesIntro.html) are packages of Unity assets (models, textures, scripts, etc) that are portable between projects (ie. built/exported from one project and imported into another). Bundles can be imported within the editor, at build time, or even [downloaded dynamically via script](https://docs.unity3d.com/500/Documentation/Manual/DownloadingAssetBundles.html).

# AssetBundle Pros
1. AssetBundles provide a mechanism for supporting parallel development of the platform, locations, and models.
1. They allow for the use of third-party assets in an open source project, since assets can be loaded and depended on without them being checked in directly into the project.
1. They reduce the size of platform builds when bundles are loaded dynamically.

# AssetBundle Cons

## Workflow Complexity
While independent development is easier with AssetBundles, coordinating changes across layers will be more challenging (will require asset bundle export/import). Further, since AssetBundles are external in the sense that the source repo is a different project, no changes should be made locally to bundles as they will be lost when the bundle is updated. This is problem common to many package managers, such as NPM.

## Runtime Complexity for Dynamic Loading
AssetBundles add significant complexities to the runtime since bundles need to be downloaded and loaded before they can be depended on within a scene. Further, Unity doesn't provide built-in solutions for handling this use case, so the downloading, caching, unloading of bundles needs to be handled in script. (Are there standard 3rd party solutions for this?)

Further, any AssetBundles loaded at runtime need to be publicly accessible, which adds additional complexity and (minor) cost to the deployment.

# Initial Requirements
* Should be easy to use locally but also compatible with Unity Cloud build which doesn't support arbitrary runtime dependencies.
  * Eliminates existing solutions that need a non-Unity runtime like [NPM](https://www.reddit.com/r/Unity3D/comments/409ymg/need_a_real_package_manager_for_unity_try_npm/), [Projeny](https://github.com/modesttree/projeny), and [packman] (https://github.com/appetizermonster/unity-packman). 
  * Cloud Build is needed for both the platform build, but also all AssetBundle builds. It should be possible to support a manual publish step, but the project will be more maintainable with automated CI pipelines/deployments.
* Should be driven by configuration that is checked into source so dependency changes are easily tracked.

# Nice to have
* Support for dynamic asset loading 
  * TimeWalk will target desktop deployments initially so dynamic loading isn't as important.
* Should have basic support for AssetBundle versions, but likely this can be managed by convention by, say, including versions in the published AssetBundle name.
* Surface the external bundles in the editor somehow (so users don't have to find and navigate to config file), maybe allow the user to modify the config from editor.
* Integration with S3/CloudFront.

# Option - External Asset Manager
* Update: Turns out AssetBundles can't have scripts that aren't compiled into the main project.
* External Asset Manager (EAM) - Unity Editor script to read a bundle config file (probably [JSON-based](https://docs.unity3d.com/Manual/JSONSerialization.html), and download the referenced AssetBundles to a project folder that is NOT part of version control (maybe StreamingAssets)
* Editor scripts can be run from the UI as well as the command line, but more importantly they can easily integrate with Unity Cloud builds (see [PostProcessBuildAttribute](https://docs.unity3d.com/ScriptReference/Callbacks.PostProcessBuildAttribute.html) or [IPreprocessBuild](https://docs.unity3d.com/ScriptReference/Build.IPreprocessBuild.html)). 
* The EAM doesn't specify how AssetBundles are built or hosted, but it is easy to configure Cloud Build to build asset bundles in addition to the player. AssetBundles should curated with the editor however. 
  * We may be able to use the same build hooks to trigger AssetBundle builds from the EAM editor script.
  * All dependent projects will need to update their config files when a new AssetBundle version is published. This could turn into a challenging bookkeeping exercise with a large dependency graph. Further, it is a manual process to create the share link for each asset bundle version once they are built. Cloud Builds do have an API so this might be automatable.
* Consider leveraging the [AssetBundles Manager](https://docs.unity3d.com/Manual/AssetBundles-Manager.html), which makes it easier to work with AssetBundles from the editor.

## Commands
* Build 
  * Builds all (editor) defined asset bundles for the current platform to `./Assets/External` directory (local to the the project directory).
  * Uploads will be versioned based on the version in the `./bundle.json` file.
* Upload
  * Uploads versioned asset bundles to configured S3 bucket.
* Delete
  * Removes all bundles from `./Assets/External` directory.
* Install
  * Downloads all asset bundles defined in `./bundle.json`, saves them to `./Assets/External`, and loads them.
* Reload
  * Calls Delete and Install.

## `bundle.json`

Checked in configuration file (in project root directory) used for specifying the asset bundle dependencies of the project, as well as the version for asset bundles exported from the project.

Example:

    {
      "version": 1,
      "dependencies": {
        "mill-valley-trees": "http://s3.amazonaws.com/timewalkorg/mill-valley-trees-v3.zip"
      }
    }

# Option - External Package Manager

Update: Cloud Build doesn't support downloaded scripts at build time since there is only a single compile step (downloaded scripts wouldn't be compiled. 

Since AssetBundles don't support scripts, we will need a different mechanism to support asset sharing between projects. Unity supports packages natively, and even uses them for its asset store. Further, the scripting API supports programmatic import and export of packages.

[AssetDatabase.ExportPackage](https://docs.unity3d.com/ScriptReference/AssetDatabase.ExportPackage.html)
[AssetDatabase.ImportPackage](https://docs.unity3d.com/ScriptReference/AssetDatabase.ImportPackage.html)

## Minimum Test

1. Export test package with asset in External folder.
1. Make sure ./Assets/External is git ignored
1. Import test package in project
1. Add test package dependency to scene.
1. Add build dependency to download and import package (hardcoded for now).
1. Checkin changes (but not the imported package assets since it is ignored)
1. Verify that build succeeded.

## Commands

* Export
  * Export all packages defined in `package.json` and upload them to S3
* Install
  * Download and import all packages from `package.json`
* Delete
  * Delete all packages in `./Assets/External`

## Example packages.json
    {
      "exports": [
        {
          "version": 1,
          "assetFolder": "./Assets/External/foo"
        }
      ],
      "external": {
        "sphere": "https://www.dropbox.com/s/n9969so8bh57jms/sphere-v1.unitypackage?dl=1",
        "cylinder": "https://www.dropbox.com/s/8j0mupy3ugcnnx2/cylinder-v1.unitypackage?dl=1"
      }
    }

# Links

* https://gist.github.com/yaeda/5410868
* https://blog.redbluegames.com/guide-to-extending-unity-editors-menus-b2de47a746db
* https://docs.unity3d.com/Manual/UnityWebRequest-DownloadingAssetBundle.html
* http://evanxmerz.com/?p=190
* http://minhhh.github.io/posts/unity-asset-bundle
* https://unity3d.com/learn/t`utorials/temas/best-practices/assetbundle-usage-patterns?playlist=30089
* https://docs.unity3d.com/ScriptReference/Networking.DownloadHandlerAssetBundle.html
- https://unity3d.com/learn/tutorials/topics/best-practices/guide-assetbundles-and-resources
- https://unity3d.com/learn/tutorials/temas/best-practices/assetbundle-usage-patterns?playlist=30089
- https://github.com/mitmadness/AssetBundleCompiler