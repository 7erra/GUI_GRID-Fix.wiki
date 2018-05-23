Welcome to the GUI_GRID Fix wiki!

Here I will give a quick rundown of the mechanics behind this mod. You can always take a look at the code which is deposited here.

# The GUI Editor
The GUI Editor doesn't rely on the default way of doing things. Most noticealble: The absence of functions from the functions library. Instead every function is defined in the GUI_init.sqf.

# Accessing the GUI Editor
So far I haven't been able to find out how the button in the escape menu spawns the GUI Editor. This might be due to how obfuscated the whole way is that BI handles the escape menu. That said, I went for a workaround. I replace the GUI Editor button with my own one and assign an eventhandler to it. This way I have complete control over this button as I am not sure what might happen to it when the default button is edited, mainly moving it and assigning eventhandlers.

# The variables
The GUI_GRID variables are usually defined in the config.cpp or description.ext. [Here is more information from the BIKI](https://community.bistudio.com/wiki/GUI_Coordinates#GUI_GRID).


