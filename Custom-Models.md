# How to change the models of hooked animals -

## 1. Create a model.
I won't be making a tutorial for this part, but I recommend using [BlockBench](https://www.blockbench.net/). You'll need the model in json form. I'll be using this model for this example.
[cow.zip](https://github.com/Lance5057/Butchercraft/files/10527918/cow.zip)


## 2. Create a Resourcepack folder. 
How to make your own resourcepack can be found [here](https://minecraft.fandom.com/wiki/Resource_pack), or you can download this prebuilt one (may not be up to date).
[butchercraft_pack.zip](https://github.com/Lance5057/Butchercraft/files/10527870/butchercraft_pack.zip)
I've provided the vanilla models and textures in this example.

## 3. Change the desired model.
In this case we'll be changing cow.json. So take the model you made in step 1 and rename the file to cow.json (File names must match exactly or they won't get overwritten) then place the file into the `models/meathook` folder. You'll be prompted to overwrite, select yes.
If you used custom textures in your model they must also be added to the pack, typically under `textures/models`. Be sure that your model is pointing to the right textures!

## 4. Add the datapack and run!
Now take the datapack that you've made (root folder should be called `butchercraft_pack`) and place it in the resourcepack folder of your minecraft instance (You can zip the entire resourcepack if desired), then run your game. If everything went properly when you place a cow on the meathook it should now show your model instead of the vanilla one!