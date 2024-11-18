There are a lot of Qunari horn textures in the game, and they can be confusing to navigate. To help you find which texture you want to edit, I've written this reference guide.

Using the Frosty Editor, you can either search for your textures by name or browse to them. They can be found under the following path:

**Characters > Generic > Qunari > Universal > Horns > Textures**

There are two types of files in this folder: TextureAsset and BundleRefTableBlueprintBundle. The images you want to edit are TextureAsset files. Let's look at an example filename for a horn texture:

**a_HRN_QN_03a_XS_BCLR**

a_HRN_QN is the prefix for all horn textures (excluding unique characters who may have their own textures in other locations). Each texture also has a unique suffix: BCLR is for diffuse images, NORM is for normal maps, and AMMS appears to be for specular maps. 

The middle part of the name in this example - 03a_XS - relates to the Horn Style and Horn Material. Let's look at the notes below to figure out which Style and Material this texture is used for.

**HORN MATERIALS**

There are eight Horn Materials in game. The materials are defined by these codes:

* 02a		material 1
* 02b		material 2
* 02c		material 3
* 02d		material 4

* 03a		material 5
* 03b		material 6
* 03c		material 7
* 03d		material 8

**HORN STYLES**

There are 49 Horn Styles in game. The styles are defined by these codes:

* S		horn style 5, 6, 7, 8, 44, 45, 46, 47
* M		horn style 1, 2, 3, 4, 9, 10, 11, 12, 16, 17, 18, 19, 28, 29, 30, 31
* L		N/A

* XS		horn style 13, 14, 15
* XM		horn style 20, 21, 22, 23, 40, 41, 42, 43
* XL		horn style 24, 25, 26, 27, 32, 33, 34, 35, 36, 37, 38, 39

* 40a		horn style 48
* 41a		horn style 49

**HOW TO USE THIS INFORMATION**

Let's go back to our example horn texture name from earlier: **a_HRN_QN_03a_XS_BCLR**. By looking at the middle part of the texture name - 03a_XS - you can tell that this texture is for Horn Material 5, for Horn Styles 13/14/15.

You can use this data to find the texture your Rook uses specifically. For example, if your Rook has Horn Style 12 and Horn Material 3, the textures you want to edit will be named "a_HRN_QN_02c_M_BCLR" (if you're editing the diffuse texture).