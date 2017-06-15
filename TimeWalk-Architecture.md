# Goals
1. Support parallel development of the TimeWalk platform, locations (scenes), and assets.
1. Support the open-source mission of TimeWalk, while also allowing for the use of third-party assets in our locations.
1. Streamline the process of creating content that can be incorporated into TimeWalk locations, including 3d models, animations, and research reports.
1. Provide an immersive and interactive virtual world, available on multiple target platforms.

# Components

## TimeWalk Platform
The Unity based virtual world project and runtime. Provides common infrastructure and game mechanics such as the TimeWalk character (first-person view), HUD assets, location navigation (eventually), etc.

## Third-party Assets
Asset bundles used within locations/scenes, but not part of the TimeWalk source code. Managed by a dedicated third-party asset pipeline that takes care of bundling assets and uploading them to S3.
 
- https://unity3d.com/learn/tutorials/temas/best-practices/assetbundle-usage-patterns?playlist=30089
- https://github.com/mitmadness/AssetBundleCompiler

## Reusable TimeWalk Assets
Various OpenSource Unity assets that can be used within locations, typically as part of a asset bundle.

## Locations
Location specific Unity scene(s) containing references to all of the assets needed to power the experience. 

## TimeWalk Website
TODO