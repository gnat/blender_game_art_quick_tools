# 🧊 Game Art Quick Tools

Adds often used features for Game Developers into the header bar. Tiny, zero dependency add-on. For Blender 5.3+

* Quick switch viewpoints. Switch orientations more intuitively (inspired by [Blender for Artists](https://www.bforartists.de/)).
* Quick Import / Export
* Special **Unreal Engine** export (inspired by [Blend File Importer](https://www.fab.com/listings/5f84f927-88b0-44b1-8757-ac2caccab624))
* Special **Substance Painter** import (specifically for Unreal Preset in Blender).
* Quick Global Search
* If you like this extension, try [Universal Transform Gizmo](https://extensions.blender.org/add-ons/universal-transform-gizmo/)

## 👁️ How does it look?

<img alt="image" src="https://github.com/user-attachments/assets/33eef43c-f531-43cf-9f7e-5faaca40a9ec" />

## 📥 Install

### Automatic: Install `.zip` directly.

📥 [Download current main from Github](https://github.com/gnat/blender_game_art_quick_tools/archive/refs/heads/main.zip)

Start Blender ➡️ Edit ➡️ Preferences ... ➡️ Get Extensions ➡️ Install From Disk... ➡️ Choose the `.zip`

Game Art Quick Tools will install and activate automatically. ✅

<img width="778" height="364" alt="install_good" src="https://github.com/user-attachments/assets/77e74313-edff-48cf-8968-7a4dcf5d8dc6" />


### Manual: Add to your extensions folder.

📥 [Download current main from Github](https://github.com/gnat/blender_universal_transform_gizmo/archive/refs/heads/main.zip)

Copy the contained `blender_game_art_quick_tools-main` to your extensions folder:

* Windows: `%APPDATA%\Blender Foundation\Blender\5.3\extensions\user_default`
* Linux: `~/.config/blender/5.3/extensions/user_default`
* MacOS: `~/Library/Application Support/Blender/5.3/extensions/user_default`

Rename from `blender_game_art_quick_tools-main` to `game_art_quick_tools`

Start Blender ➡️ Edit ➡️ Preferences ... ➡️ Add-ons ➡️ Game Art Quick Tools ✅

## 🟧 Blender to 🟩 Substance to 🟦 Unreal Workflow

Take ONE simple prop all the way through (Model ➡️ UV ➡️ Texture in Substance ➡️ Import into UE). You'll hit every pipeline problem on something small and cheap to fix.

There's no decent way to migrate a material between these softwares automatically.

UE5 Mannequin Explained: https://www.youtube.com/watch?v=CgqYlF45fcM

* 🟩 Substance Painter
  * Import from Blender
    * **Turn auto-unwrapping OFF in Substance. Unwrap in Blender.**
      * 🟡 Why? Exporting Substance UV's back to Blender is a hassle.
        * If you must: Re-import the fbx into blender: Object Mode ➡️ Select Object ➡️ Link/Transfer Data ➡️ Copy UV Maps.
  * Export to Blender
    * **Preset: Unreal Engine**
      * 🟢 Natively imports into Unreal. Makes ORM (AO, Roughness, Metallic), Normal Map is Direct X format.
      * 🟡 Blender requires custom shader to use ORM, Normal Map in Direct X format.
    * **Preset: Blender**
      * Native, from Shader node editor: CTRL + SHIFT + T .. select textures.
      * [Substance Texture Importer](https://extensions.blender.org/add-ons/substance-textures-importer/) also works.
      * 🟡 No default Blender shader has AO. Needs custom shader to support AO if you want it.
* 🟧 Blender
  * Export to Unreal
    * **Set pivot/origin:** Put it where the object should "sit". (Bottom center for props.)
    * **Apply all modifiers:** Object ➡️ Convert ➡️ Mesh
    * **Apply all transforms:**. Object Mode ➡️ CTRL+A ➡️ All Transforms
    * **Join all meshes:** Object Mode ➡️ CTRL+J
    * **1 material per texture set:** Keep it simple. Blender material nodes do NOT transfer to Unreal.
    * **Find invisible faces:** Header ➡️ Overlays ➡️ Face Orientation. (Red faces will look broken or missing in Unreal.)
    * **Animation:** 
      * **Unreal only sees Blender NLE Editor animations:**  Remember to push them down.
      * **Export animation seperately. Why?** Lets you update animation without deleting your Unreal model setup and material setup.
      * **Optimise poly count. Why?** High poly count animation is very slow. Stay under 1 million.
      * **Optimise weight painting. How?** Weight Paint Mode ➡️ Vertex Selection Mode ➡️ Select All ➡️ Weights ➡️ Limit Total. Don't go lower than 4. ([source](https://www.reddit.com/r/godot/comments/1sa7n7w/comment/odu9e9i/))
      * ⚠️ Troubleshooting
        * Animations shrinking? Your size and/or scale is not correct.
        * Unreal Error: "Ref post is incorrect". Rename root bone from "**Armature**" (can just add a period).    
* 🟦 Unreal
  * Import from Blender 
    * `Interchange.FeatureFlags.Import.FBX 0` Turn off interchange so you can re-import stuff.
    * Content Drawer ➡️ Import
      * Choose a master material (with base, normal, orm, etc.) when importing lots of assets.
    * ⚠️ Troubleshooting
      * Unreal Error: "Ref post is incorrect". Rename root bone from "**Armature**" (can just add a period).
