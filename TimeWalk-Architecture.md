# Goals
1. Support parallel development of the TimeWalk platform, locations (scenes), and assets.
1. Support the open-source mission of TimeWalk, while also allowing for the use of third-party assets in our locations.
1. Streamline the process of creating content that can be incorporated into TimeWalk locations, including 3d models, animations, and research reports.
1. Provide an immersive and interactive virtual world, available on multiple target platforms.

# Components

## TimeWalk Platform

The Unity based virtual world project and runtime. Provides common infrastructure and game mechanics such as the TimeWalk character (first-person view), HUD assets, location navigation (eventually), etc.

- Distributed to end users
- Built and maintained by TimeWalk core
- Support for multiple platform targets
- Streamed asset dependencies
- Locations and their asset dependencies are streamed
- Platform systems and assets might also be streamed
- Remote configuration driven, including available locations

Components
- Main Title Screen
- HUD
- Location navigation and loading
- Atmosphere/regional weather/time of day

## TimeWalk Locations

Location specific Unity scene(s) containing references to all of the assets needed to power the experience. 

- Managed by regional TimeWalk communities
- Built and distributed as versioned asset bundle, downloaded and cached by platform
- Components 
-   Point in time scenes
-   Local weather
-   Terrain
-   Street/landscape features
-   Buildings
-   May be streamed as individual asset bundles or as a group
-   Might include multimedia
-   Location Multimedia
-   Images, Videos, research reports, oral histories

## TimeWalk Assets

Asset bundles allow us to abstract the different components of the architecture in order to support parallel development and dynamic app updates.

Reusable open source assets appropriate for different time periods will be checked into a repo under TimeWalkOrg and compiled as an asset bundle.

Third-party asset bundles can be used within locations/scenes, but are not part of the TimeWalk source code and are managed by a dedicated third-party asset pipeline (likely configuration driven).
 
- https://unity3d.com/learn/tutorials/topics/best-practices/guide-assetbundles-and-resources
- https://unity3d.com/learn/tutorials/temas/best-practices/assetbundle-usage-patterns?playlist=30089
- https://github.com/mitmadness/AssetBundleCompiler


Curated third-party asset bundles appropriate for certain time periods (assets themselves are not checked in).
 
# TimeWalk Repos
 
## timewalk
- Platform project repo
- CI builds will create release candidates for distribution
- Issue tracker for TimeWalk as a whole
## location-_[location name]_
- Ex. mill-valley-ca
- Location project repo
-   Scenes, assets, asset references required for a given location
## assets-_[asset bundle name]_
- One or more assets published as asset bundle via CI.
- Worst case we will need to do this manually in editor!
- Could be checked in directly or curated list of assets that are aggregated and published as asset bundle.

## timewalk-builder
- (Only needed if we use external CI service)
- Docker build image containing dependencies for:
-   Creating asset bundles from one or more assets
-   “Compiling” third-party assets into asset bundles (as specified in configuration)
-   Running automated tests
-   Publishing asset bundles to S3
- Will likely require Unity3d dependency and license file somehow
- Not clear if cloud build will support the use case.

## timewalk-site
Or could just stick with square space for now…

# TimeWalk Builds and Deployment

Unity Cloud Builds are an ideal platform for integrating CI into a Unity project, but unfortunately it has some limitations that make it incompatible without our architectural goals (no support for external asset references that contain scripts). There may be ways around this Cloud Build issue (scripts as text and loaded programatically reflection) but they are too complex to try and tackle at this time. We could also setup an independent Unity build pipeline on EC2 or with Docker and a CI service, but that too is complex and risky at this point in time

For now, we will use a streamlined but manual process for reusing assets between architectural components. For example, here are the steps to load a location in the platform: 
1. git ignore ./Assets/External folder in all Unity project repos
1. commit all changes to the location project (optionally tags a release)
1. export the location project scene and assets as an asset package with known folder structure (eg. ./Assets/External/foo), and upload it to a publicly available location (S3 or Dropbox)
1. [on platform dev box] download the location package 
1. import location package in platform project
1. assets from location package should now be present in ./Assets/External/foo, though not checked in since entire folder is git ignored
1. Add dependencies to new location assets
1. checkin changes and build platform

The main challenge with this workflow is keeping track of which packages have been imported, so we will be building some minor tooling to import packages from a config file that is checked into source. Thus, instead of importing package directly we would parse the config file, download the referenced packages, and then import them.

See https://github.com/TimeWalkOrg/timewalk/wiki/Reusing-Assets---AssetBundles-vs-Packages for more info.


