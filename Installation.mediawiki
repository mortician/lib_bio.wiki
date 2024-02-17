Install Blender 2.79, not later. The plugin currently isn't working with Blender 2.80+, support is planned.
Make sure you have Python 3.6 installed.

Download the linked archive or the master copy of the repository.

Copy/extract the "lib_bio" folder and the io_rdt_blender.py file from the archive to your Blender script addon folder (e.g. "C:\Users\YOUR_USER\AppData\Roaming\Blender Foundation\Blender\2.7x\scripts\addons") (!!! Note that this current version will only work with Blender 2.79, Blender 2.8 might be supported in the future...

Go to File>User preferences, go to "Addons" press the "Install addon from file..." button on the lower part of the User preferences window and select the "io_rdt_blender.py" in your script folder (see path example above)

Find the addon under "Supported Level" "Community" on the left upper side of the window, search for "Import-Export: BIOHAZARD RDT" and activate it by checking the checkbox

You can now use the RDT file import by using "File>Import>BIOHAZARD RDT (.RDT)"