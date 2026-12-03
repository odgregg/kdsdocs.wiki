

# Sharing paint jobs

## Find the Paint Jobs folder

### Windows

1. Press Windows + R to bring up the run dialog
1. Enter the following and press enter: %LocalAPPDATA%\Kingdom Death Simulator\Paint Jobs

NOTE: I haven't confirmed if this folder exists before you save your first paint job. Can anyone confirm this?

NOTE: Backup the files in this folder in case you overwrite the wrong file later. 


## Exporting paint jobs
Note: The BIN file is the only file you should share. The paired JSON file contains your email address, so you probably don't want to share that publicly.

If you want to verify this take a copy of the BIN file and change the extension from BIN to ZIP. You can now open it as a ZIP file and inspect the files it contains.

1. Go into KDS
1. Enter the painting room in the basement (through the last door on the left before entering the main game room)
1. Select the desk
1. Select the miniature you want to paint/import (select the Expansion->Miniature)  
    <img width="518" height="221" alt="image" src="https://github.com/user-attachments/assets/727e83a4-f363-419d-8a99-9e8f7932ca2d" />
1. Save the paint job (this will create your local JSON and BIN files)  
    <img width="185" height="74" alt="image" src="https://github.com/user-attachments/assets/f0ec23e4-02ed-4112-8f31-1f3f48dee71f" />
1. Copy the BIN file that was just updated in the Paint Jobs folder. You can confirm it's the correct one by opening the matching JSON file and checking that the description matches the model you want to share.

So, to share the paint job you supply the xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx.bin file and specify the expansion->miniature that it's for.

I suggest you name the file \<artist\>-\<expansion\>-\<miniature\>.bin so it's easy to identify. Some examples
* Odgregg-Core Game-Erza.bin
* PaperBag-Red Witches Expansion-Red Witches Male Armor A.bin



## Importing paint jobs

You first need to identify your personal ID for the miniature you are planning to import. This is a GUID that will be of format xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx

1. Go into KDS
1. Enter the painting room in the basement (through the last door on the left before entering the main game room)
1. Select the desk
1. Select the miniature you want to paint/import (select the Expansion->Miniature)
1. Save the paint job (this will create your local JSON and BIN files)
1. Go to the Paint Jobs folder. There should be two files that have just been created/updated (sort the files by modified date to make them easier to identify)  
    <img width="533" height="128" alt="image" src="https://github.com/user-attachments/assets/d1dc9761-0561-4edd-8cd9-f1a89f56e757" />
1. Copy the GUID from the file name and rename the downloaded/shared BIN file to that GUID
1. Copy that file to the Paint Jobs folder to overwrite
1. Back in KDS, switch to a different model then switch back to the one you just imported. You should see the newly imported paint job


# Painting tips

Undo:
* There is only one undo level. If you are unhappy with something just painted, decide if you want to undo it immediately or not before proceeding.
* You can backup the local file after you save the miniature if you want a checkpoint before trying something more major.

Switching tools
* Hold Q to activate the hairdryer
* Press the number key for the tool you want to switch to.  
    <img width="542" alt="image" src="https://github.com/user-attachments/assets/89cfd6f8-7c20-4193-ba77-5d4565d506a4" />


Paint brush
* Double click water pot to instantly rinse and dry brush
* Hold shift to reduce the size/flow of the brush
* Paint, and particularly wash, is affected by gravity. It will flow in down in accordance with whatever angle you have the miniature rotated at.

Air brush
* The dot in the centre of the air brush circle determines the point on the miniature you are aiming at. Keeping that within a close part of the miniature makes it less likely that you will air brush parts behind it. As soon as that dot moves off the close part it will start spraying directly on whatever part it has now moved on to.
* Use Z and C to adjust the trigger (or shift+wheel)
* Press V to toggle the spray from above setting
* The air brush (and normal brushes) have a maximum capacity.
  * Think of the full paint or water bars as being 100% full of only that component. The pot has a total capacity of only 100%, so once the combined total of paint and water reaches 100% you can't add anymore paint, water or retarder.  
  * So in this example, when you click on the retarder to try and add some to the pot nothing will happen  
    <img width="150"  alt="image" src="https://github.com/user-attachments/assets/64ef12ef-c931-4883-b453-17a0d5c54167" />
  * Spray some of the paint onto the paper towel to make room and then you can add retarder  
    <img width="131" height="57" alt="image" src="https://github.com/user-attachments/assets/fa7ec7ea-22a0-44e4-8233-68ae9b479aed" />
  * NOTE: Retarder seems to be counted in the water total



Primer
* Use the [ ] (square brackets) keys to change the size of the primer spray

Water/Paint pots
* Right click to bring up options. eg. reset colour, get fresh water
* The water will get discoloured as you use it (right click to refresh it as above, or press F)

Use the layers
* To provide better access to the underneath recesses of the miniature turn off the base layer by clicking it
NOTE: If you put wash on the miniature when the base is hidden, the wash will flow onto the base.

