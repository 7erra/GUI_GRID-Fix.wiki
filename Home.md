Welcome to the GUI_GRID Fix wiki!

Here I will give a quick rundown of the mechanics behind this mod. You can always take a look at the code which is deposited here.

# The GUI Editor
The GUI Editor doesn't rely on the default way of doing things. Most noticealble: The absence of functions from the functions library. Instead every function is defined in the GUI_init.sqf.

# Accessing the GUI Editor
So far I haven't been able to find out how the button in the escape menu spawns the GUI Editor. This might be due to how obfuscated the whole way is that BI handles the escape menu. That said, I went for a workaround. I replace the GUI Editor button with my own one and assign an eventhandler to it. This way I have complete control over this button as I am not sure what might happen to it when the default button is edited, mainly moving it and assigning eventhandlers.

# The variables
The GUI_GRID variables are usually defined in the config.cpp or description.ext. [Here is more information from the BIKI](https://community.bistudio.com/wiki/GUI_Coordinates#GUI_GRID).

# Fixing the variables
The core of this mod. The mod creates the GUI Editor by calling a different function than vanilla A3. It is essentially the same function but with one line altered:  
`GUI_fnc_gridSet = compile preprocessfilelinenumbers ("TER_guigridfix\fnc\GUI_fnc_gridSetNew.sqf");`  
(- GUI_initNew.sqf, line 47)  
And right there the magic happens. The __size_ variables are adjusted so they actually use the defined macros. Before they were just using the default absolute values with the adjusted width and height of tiles. The only macro that was working was the GUI_GRID_H macro:  
Before:  
`_size = if (count _this > 0) then {_this select 0} else {[0,0,1,1]};  <br />
...  <br />
_gridX = if (count _this > 1) then {_this select 1} else {_sizeW / 40};  <br />
_gridY = if (count _this > 2) then {_this select 2} else {_sizeH / 25};  <br />
`  
After:   
`_size = if (count _this > 0) then {_this select 0} else {[  <br />
	"safezoneX",  <br />
	"safezoneY + safezoneH - (((safezoneW / safezoneH) min 1.2) / 1.2)",  <br />
	"safezoneW",  <br />
	"1"  <br />
]};  
...  
_gridX = if (count _this > 1) then {_this select 1} else {  <br />
	"((safezoneW / safezoneH) min 1.2) / 40"  <br />
};  <br />
_gridY = if (count _this > 2) then {_this select 2} else {  <br />
	"(((safezoneW / safezoneH) min 1.2) / 1.2) / 25"  <br />
};`  
