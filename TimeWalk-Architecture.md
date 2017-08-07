<!--- Use HTML syntax to comment --->
# Goals
1. Support parallel development of the TimeWalk platform, locations (scenes), and assets.
1. Support the open-source mission of TimeWalk, while also allowing for the use of third-party assets.
1. Streamline the process of creating content that can be incorporated into TimeWalk locations, including 3d models, animations, and research reports.
1. Provide an immersive and interactive virtual world, available on multiple target platforms.

# Architectural Components

## TimeWalk Platform

The Unity based virtual world project and runtime. Provides common infrastructure and game mechanics such as the TimeWalk character (first-person view), HUD assets, location navigation (eventually), etc.

- Distributed to end users
- Built and maintained by TimeWalk core
- Support for multiple platform targets
- External asset dependencies
  - Locations and their asset dependencies are managed in external repos
  - Platform systems and assets might also be managed in external repos
- Remote configuration driven, including available locations

Components
- Main Title Screen
- TimeWalk UI (HUD)
- Location navigation and loading
- Model annotation system
- Atmosphere/weather/time of day
- Animations
- Multimedia
- Web view component

## TimeWalk Locations

Location specific Unity scene(s) containing references to all of the assets needed to power the experience. 

- Managed by regional TimeWalk communities
- Built and distributed as versioned asset packages, downloaded and compiled as part of the TimeWalk platform build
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

Asset packages allow us to abstract the different components of the architecture in order to support parallel development and third-party assets.

Reusable open source assets appropriate for different time periods will be checked into a repo under TimeWalkOrg, compiled into an asset package, and hosted for incorporation in other TimeWalk components/projects.

Third-party asset packages can be used within locations/scenes, but are not part of the TimeWalk source code and are managed by dedicated third-party asset repos. There could also be multiple curated third-party asset packages appropriate for certain time periods (assets themselves are not checked in) that could be made available to different TimeWalk locations.
 
# TimeWalk Repos
 
## timewalk
- Platform project repo
- CI builds will create release candidates for distribution
- Tech wiki
## location-_[location name]_
- Ex. `location-mill-valley-ca`
- Location project repo
-   Scenes, assets, asset references required for a given location
## package-_[asset package name]_
- Ex. `package-mill-valley-cars`
- A Unity project containing one or more assets that are exported and hosted remotely.

## timewalk-builder
- (Only needed if we use external CI service)
- Docker build image containing dependencies for:
-   Creating asset bundles from one or more assets
-   “Compiling” third-party assets into asset bundles (as specified in configuration)
-   Running automated tests
-   Publishing asset bundles to S3
- Will likely require Unity3d dependency and license file somehow
- Not clear if cloud build will support the use case.

## timewalk-website
Or could just stick with square space for now…

# TimeWalk Builds and Deployment

Unity Cloud Builds are an ideal platform for integrating CI into a Unity project, but unfortunately the service has some limitations that make it incompatible without our architectural goals (no support for external asset references that contain scripts). There may be ways around this Cloud Build issue (scripts as text and loaded programatically via reflection) but they are too complex to try and tackle at this time. We could also setup an independent Unity build pipeline on EC2 or with Docker and a CI service, but that too is complex.

## Manual Asset Reuse
For now, we will use a streamlined manual process for reusing assets between architectural components. For example, here are the steps to load a location in the platform: 
1. git ignore ./Assets/External folder in all Unity project repos
1. commit all changes to the location project (optionally tags a release)
1. export the location project scene and assets as an asset package with known folder structure (eg. ./Assets/External/foo), and upload it to a publicly available location (S3 or Dropbox)
1. [on platform dev box] download the location package 
1. import location package in platform project
1. assets from location package should now be present in ./Assets/External/foo, though not checked in since entire folder is git ignored
1. Add dependencies to new location assets
1. commit changes and build platform

## External Package Manager
The main challenge with this workflow is keeping track of which packages have been imported, so we have a built a simple editor extension, (External Package Manager)[https://github.com/TimeWalkOrg/external-package-manager], to help bulk import/export packages as specified in a config file that is checked into source. Thus, instead of importing a package directly, we can parse the config file, download the referenced packages, and then import them.

## Asset Bundles vs Asset Packages
See https://github.com/TimeWalkOrg/timewalk/wiki/Reusing-Assets---AssetBundles-vs-Packages for more info.
 

