# Debugging the TabNine sublime plugin

Find your [sublime packages folder](https://www.sublimetext.com/docs/3/packages.html).

You need to have a `TabNine` folder inside the packages folder.
You can achieve that by cloning [this repo](https://github.com/codota/tabnine-sublime) directly into the TabNine folder, or by cloning it elsewhere and creating a symlink.
Make sure that TabNine folder is the root of the repo. For example, `TabNine.py` needs to exists directly under the `{packages}/TabNine/` folder.

Once you do, restart sublime, and you should have the plugin loaded. Make sure by typing `tabnine::version` in the text editor.

Whenever you edit the code it will reload the plugin.

If you add debug prints, you should see them in the console window (Ctrl+~), so that's the best way to debug the code.

Good Luck :-)
