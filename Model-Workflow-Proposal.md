<!--- Add comment using HTML comment syntax --->
# Goals

The model workflow should be easy for students/users to execute on their own and make it easier to integrate their work into the world. The workflow doesn't detail how to create the model itself, but the steps users should follow to load and validate their models in TimeWalk.

The general approach is to load the model in a minimal "layout" project, which will help the user locate the model in-world and eliminate obvious modelling issues with scale, textures, etc. It is recommended that users import their model as early as possible, and reimport the model often to make sure it remains compatible.

# Initial Model Workflow
1. Create and save a 3d model in [Sketchup](https://www.sketchup.com/)
1. Download and run the latest layout Unity project (Bare-bones Unity project with basic terrain features and a city layout to help locate the model in-world.) 
1. Import the saved Sketchup file (*.skp) for the model 
1. Adjust scale to match terrain (see [how-to](https://docs.unity3d.com/Manual/HOWTO-ImportObjectSketchUp.html))
1. Add prefab to scene (under appropriately named object)
1. Verify location, scale, and textures
1. Use the Reimport command from the prefab context menu to reload the model

# Final Model Import

1. User imports final model into the layout Unity project.
1. User exports layout scene as a Unity Package
1. TimeWalk team loads the package in the official project, leveraging the position coordinates from the layout scene. (We should consider automating this process to make it repeatable.)

# Links 
* https://docs.unity3d.com/Manual/HOWTO-ImportObjectSketchUp.html
* https://docs.unity3d.com/Manual/HOWTO-ArtAssetBestPracticeGuide.html
* https://docs.google.com/document/d/1ymlj-FWEAreFaDb0hsCdQBiL7bpi7GMh1_eTa4zXsk4/edit
