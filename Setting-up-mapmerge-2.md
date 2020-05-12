Mapmerge2 is an alternative method of map formatting designed to produce a more readable diff (which is helpful for reviewing purposes) and produce less conflicts (which is good for everyone).

**If you are only planning on making a one time contribution, it might be best skipping to [[Manual use|Setting up mapmerge 2#Manual use]]**

### Prerequisites
* Mapmerge2 relies on Python 3.6, available here: https://www.python.org/downloads/
    * Python must also be in your PATH, which is an option in the installer available above.
* After installing Python, run **requirements-install.bat** in tools/mapmerge2/, which will seek out and grab all the little additional things you need.

### Setting up the merge driver
Just like jmerge, mapmerge2 has a Git hook merge driver: Move to the tools/hooks folder in your local copy and run **install.bat**. (Non-Windows users, run **install.sh**) This should theoretically automagically do everything for you now. Wow!

### Manual use
If you prefer, you can still manually use the tools much like you could use jmerge.

1. Prepare maps: Run **Prepare Maps.bat**
1. Make your changes: Make sure you save your work!
1. Exit DreamMaker: DreamMaker will fight tooth and nail to de-convert the map from the new format back into its default format. Close DM to ensure this can't happen - and don't open it again until after you've committed!
1. Run the map merger: Run **mapmerge.bat** and select the map you edited to merge.


### Converting dmms to TGM

1. Convert: Run **convert.py**
1. Choose: Select the ID numbers of the maps you want to convert.
1. Commit: Commit your changes!


### Help!
Head over to Discord/IRC and speak up in the coding channel. Someone there should be able to help you. 