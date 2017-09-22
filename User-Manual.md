# Introduction
This documentation provides a guide on how to interact with the graphical user interface. The different menus and interaction interfaces are described.

# Start of the program
On the start-up of BCozy the connections to your smarthome is initialized. During this progress, an overlay is shown, that tells in which state of the start-up routine the program currently is. 
After successfully initializing BCozy the GUI with its elements should be visible and if available a room plan might be loaded into the view. 

# Description of GUI Elements
The GUI is separated into three main parts. Additionally, there are small bars on top and on the bottom of the interface. The upper bar is designed to show the current time to the user and the lower bar to show some extra information related to the current mouse or touch reference explained in the info bar chapter.
The main part of the GUI is the room plan that is located in the middle of the screen. Actually it is covering the whole interface, so it seems like the two menus on the left and on the right side are floating on top of it. The two menus are the main menu on the left side and the Unit-control menu on the right side. 
The GUI is designed to be controlled by a mouse or by a simple touchscreen interface. Therefore most of the actions are click based and do not require a keyboard.

![GUI Overview](https://github.com/openbase/bco.bcozy/blob/master/prototyping/bcozy_gui_overview.png)

# Location navigation
The biggest part of the GUI is the room plan. Once it is loaded, the current plan is shown as a 2D map of the environment. Different aspects of the plan are visualized in different shapes and grey shades. Solid walls consist of a bright white border and are painted in a bright grey. Windows that are placed within walls are slightly cross-striped with different grey tones. Doors that can be opened have the same background color as a room and have hatched outlines. Areas within a room are highlighted with a slightly brighter grey.

## Location plan layers
Bcozy provides three different view modes for different purposes. To switch between these views there is a select button in the bottom right corner of the location view which pops up the different options when it is clicked.

![Change view options](https://github.com/openbase/bco.bcozy/blob/master/prototyping/bcozy_view_change.png) 

The couch symbol is connected to the default view. It is described below (see Room plan interaction). The thermometer opens the _maintenance layer_. It gives an overview over all maintenance-related units, namely batteries, tamper detectors, temperature sensors and smoke detectors. The units are displayed if they have a defined position. The display is not dependent on the selected room, all units are visible, whether their room is selected or not.

The _editing layer_ can be opened with a click on the eye symbol. It displays all units from all rooms of all types, given they have a position and a defined symbol. Some units might not be visible if their type is not implemented yet. In future versions of Bcozy this layer is supposed to allow a re-positioning of the units.

![Editing layer](https://github.com/openbase/bco.bcozy/blob/master/prototyping/bcozy_gui_editinglayer.png) 

## Room plan interaction
There are several ways to interact with the room plan. Single rooms can be marked by a simple click on them. After a room is selected it is possible to also click on one of its areas within the room to select. There is a visible feedback while you hover with the pointer over a room or area to visualize which one you are about to click.
The whole floor plan can be moved by simple actions. First there is the option to zoom in and out of the plan by simply using the scroll wheel of the mouse input or by using the equivalent touch gesture. To move the plan to a certain direction you have to click and hold on a point of the plan and just drag it over the surface. There is also the option to automatically center and zoom into a room or a certain area by double-clicking on it. A double-click outside the floor plan adjusts the view to the complete view again.

## Controlling units on the location plan
The _default_ view shows the room plan and contains control elements for lamps. 

![Control lights on location plan](https://github.com/openbase/bco.bcozy/blob/master/prototyping/bcozy_gui_lightbuttons.png) 

For every room there is one lightbulb-shaped button that controls all the light units in the room. If a room is selected, additional buttons are displayed: For every lamp in the selected room there is one control button. In both cases, a simple click on the lightbulb switches the light on or off. A right click opens an additional control element, if the light unit is a colorable light. It contains a color wheel and a rectangle for the hue selection. One more right click closes the color selectors.

![Control light color](https://github.com/openbase/bco.bcozy/blob/master/prototyping/bcozy_gui_colorwheel.png) 

If lamps are on the exact same position, a button appears that groups these units. A small number indicates how many units have been grouped. With a click on this button, the hidden buttons for every single unit appears. The buttons work exactly like the other lamp buttons. They automatically hide again when the mouse leaves this area.
This kind of grouping is only applied on this layer.

![Grouped light buttons](https://github.com/openbase/bco.bcozy/blob/master/prototyping/bcozy_gui_groupedlamp.png)

![Grouped light button expanded](https://github.com/openbase/bco.bcozy/blob/master/prototyping/bcozy_gui_groupedlamp_extended.png)


# Main Menu
On the left side of the interface the main menu is placed. The menu has two different appearances. These are the expanded standard view where every element is fully shown and the retracted view where just the icons of the menu sections are still visible to have a wider view of the floor plan.
The first element of the menu shows the connection state to the database and the apartment. 
Underneath the user login screen is placed to log in with your account. This screen is followed by the user control where all logged in users of the apartment are shown with their current state of action.
At the bottom of the menu there is a small settings area to change the language or the theme. 

![Main menu expanded view](https://github.com/openbase/bco.bcozy/blob/master/prototyping/bcozy_main_menu_expanded.png) ![Main menu retracted view](https://github.com/openbase/bco.bcozy/blob/master/prototyping/bcozy_main_menu_retracted.png)

## Connection state icon
To visualise the current state of connection two different icons are shown. These icons stand for ‘connected’, ‘connection problems’. Additional to these, little arrows pointing up or down are shown to visualize whether data is send or received.
 
![Connection state icons](https://github.com/openbase/bco.bcozy/blob/master/prototyping/bcozy_connection_icons.png)

## How to log in as a user 
To log in as a user you must first click on the login button placed in the login area. Afterwards a common login screen is visible where the username and password must be typed in. Afterwards click on the login button. If you want to cancel the login process just click on the back button in the top right corner. If you want to log out the current user click on the logout button. 

![Login button](https://github.com/openbase/bco.bcozy/blob/master/prototyping/bcozy_login_1.png) 

![Login interface ](https://github.com/openbase/bco.bcozy/blob/master/prototyping/bcozy_login_2.png) 

![Logged in view](https://github.com/openbase/bco.bcozy/blob/master/prototyping/bcozy_login_3.png)

## How to switch a theme
To switch the theme to another defined theme you must click on the theme pull down menu and just select the theme that should be active. 

![Switch theme menu](https://github.com/openbase/bco.bcozy/blob/master/prototyping/bcozy_settings_3.png)

## How to switch the language
To switch the language to another defined language you can click on the theme pull down menu and just select the language that should be active.

![Switch language menu](https://github.com/openbase/bco.bcozy/blob/master/prototyping/bcozy_settings_2.png)

# Unit Control Menu
To interact with the smart home system, the right menu should be used. In this menu all currently available bco units can be found to get information about the current state or to manipulate the smart home. In the following an explanation is given on how to interact with the units and which information the units provide.

## Interaction with bco units
The current selection of units is based on the marked location. If non location is marked all available units are provided by the unit control menu. The units itself are grouped by types like _battery_ or _colorable light_. A single click extends a list of all units of the same type.
To de-/activate a selected unit, a single further click at the unit should be done. Some units like pure sensor units do not provide control abilities but deliver information about environmental states or measurements. In this case they have passive information only and no direct interaction possibility, examples can be motion, battery, etc.
A double click expands/unrolls the individual unit menu, assumed there is additional information provided. In the expanded mode the unit offers two interaction panes (passive/active), which are explained in the following.

## Main Function Pane
The main function pane (upside) of each unit provides the most important unit information and interaction. In a short outlook an associated icon, the unit name and a current state overview are given. If the unit provides control abilities (e.g. lamp), the state can be manipulated via the displayed interface (e.g. switch button).
In the case of connection problems or similar, the states of the units can't be displayed and are shown as interrogation points.

## Sub Pane
The sub pane (underside) of the unit provides secondary information and/or control elements. At this juncture only some units have secondary function or rather a sub pane. So, don't worry, if a unit can't be expanded.
Units with optional interaction are e.g. _colorable light_ and _temperature controller_. They allow the color manipulation and the adjustment of the current temperature.

# Info bar
The info bar at the bottom of the GUI is providing further information of objects that the user is pointing at. For example the name of a room or an area is shown if you hover above it.

---

Additions to the Wiki

---

# Main Menu

## Login

> Addition to [How to log in as a user](https://github.com/openbase/bco.bcozy/wiki/User-Manual#how-to-log-in-as-a-user): Mention default admin account (admin/admin)

## Logout

> Obviously. But does this need an extra section?

# Settings Menu (top right)

> - What can we do in the settings?
>     - (Currently) can be used to access the settings menu which allows you to adjust your account information and preferences, and as an administrator change user and group permissions or register new users. 
> - What can we see after clicking the settings icon?
>     - Describe in short what the tabs do

## Change User Information and Settings

> - What can we do here?
>     - Change Username, fore- and last name, etc. 
>     - (Remove account if implemented)
> - What do we see?
>     - How does the formula save? (Not the usual save button, but click on the pencils)

## Change user and group permissions

> - What can we do here? 
>     - Change user and group permissions.
> - What can we see?
>     - Describe tabs of table view in short.

### Type

> - What is a type?
>     - Groups a couple of units together.
> - We'd basically only explain that we can expand a type by click and double click to see its units.

### Units

> - What is a unit?
>     - Anything. :-)
>     - We basically change permissions on units.
>
> - What happens when we select a unit? 
> - What do we see now?
>     - Describe Usergroups / Permissions
>     - Usergroups: A group consists of users and grants them permissions to a unit. A group has permissions. All users in that group has the permissions that the group has. This seems to be obvious, but might need explanation nevertheless.
>     - Permissions: Describes things that users can do with a unit
>         - Read
>         - Write
>         - Access

### Grant or revoke permissions

> - How can we grant permissions?
>     - Check boxes and press save or add a particular user to a group that already has permissions.
> - Describe dropdown menu, checkboxes and Save button
> - How can we revoke permissions?
>     - Uncheck boxes and press save or remove a particular user from a group.

## Registration

> - What can we do?
>     - Register a new user
> - What can we not do? 
>     - Register a client -> input wiki link to client registration
> - What do we see?
>     - First/lastname fields not necessary to describe, but maybe usergroups, admin checkbox, register button
> - How do we know which fields are required?
> - What happens if we input something wrong? Or when the server had an error?