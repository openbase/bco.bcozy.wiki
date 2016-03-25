# Introduction
This documentation provides an overview of the bcozy software and its implementation.
The program structure, several elements and implementation details are explained to allow a better understanding of the software for future development and enhancements. 

# Overall layout
The overall layout is structured into at least to different layers and two menu areas as well as other floating elements.
In the foreground (layer) the menu structures and main control elements are located and in the background the interactive floor plan is shown.
On the left side one can see the main menu which is expandable to allow as much space as possible for the floor plan to be displayed. The context menu is located on the right side and shows pane elements depended on the actual selection from the floor plan. The pane elements allow to observe current values and adjustment to new values.
On the top the current time is displayed and at the bottom info messages can be shown, where necessary. Two floating buttons are located in front of the floor plan two allow direct actions and manipulation of the view.
In the background (layer) the floor plane is drawn based on the information provided by a separate software (location registry).

![Sketch of the overall layout](https://github.com/DivineCooperation/bco.bcozy/blob/master/prototyping/general_layout.png)

The main file `BCozy` creates the JavaFX Application and initializes the JavaFX Stage where a StackPane is added to combine the foreground and the background in one layout. Additionally controllers are initialized and the `RemotePool` is created to allow communication with the external applications which provide location, device and user data.

## Main Menu
The main menu is defined in the `MainMenu` class. Its width can be toggled by the floating button at the top. Therefore two different layouts are used and the contents are added during the moment when the width is toggled, to avoid redundant elements in both. This is done in the `maximizeMainMenu` and `minimizeMaiMenu` methods.
The class also provides Getter-Methods for the various panes which are located within. This allows the distinction of the view and layout of the elements and the control logic in another (controller) class. The panes are described in the following sections. For visual attraction most of the panes extend from the class `PaneElement` which defines a material design style to make all panes look similar in the outer borders.

### ConnectionPane
The `ConnectionPane` class was developed to allow a graphical representation of the connection status to the database. It is capable of showing incoming and outgoing data, showing an unknown and a fully functional connection status. The methods `connectionEstablished`, `connectionProblem`, `uploadActive` and `downloadActive` allow to trigger the a status change / representation from outside the class.
The connection pane is shown see same way for the expanded and for the collapsed main menu. The graphical representation is realized through the combination of different sized `SVGIcon`s in a GridPane Layout.

_At the moment the functionalities are not connected to the `RemotePool` so the connection status is not shown yet. It has to be figured out which is the best way to check the connection status during runtime and request of data must trigger the upload method as well as receiving data should trigger the download method._

### LoginPane
The `LoginPane` class implements the graphical elements for three different states that can appear. The pane should allow a user to login to the application which could be used for different modes (Admin, User, Superuser, etc.). In the beginning the state `LOGIN` is active. This state simple displays a Login-Icon. If this is clicked, the content of the pane is exchanged and the state is changed to `LOGINACTIVE`. Now a form is presented to the user which allows him to enter his username and a password. This muss be confirmed with a click on the Login-Button. Wrong credentials are clearly visualized for a good user experience. If the login was successful, the state is changed to `LOGOUT`. The pane shows a user icon and a button which allows the user to logout of the application and return to the `LOGIN` state again. If the main menu is collapsed, the pane only shows an icon which represents the current state of the pane.

_The pane was not connected to further procedures yet. The credential database must be provided from another application and checking which user is currently logged in, must be supported by the other parts of the bcozy application as well to make this useful. Right now the user "Admin" with no password is hardcoded into the application._

### UsersPane
### SettingsPane
## Context Menu
### Device Panes
#### Automatic Generation of Device Panes / Connection to DeviceManager
## LocationPane / Floor plan / Background Pane
### Drawing of the various elements
### User Interaction (Dragging, Zooming, ...)
### Connection to the LocationManager / Remote Pool
## Menu Header
## InfoPane / Footer
## Foreground Pane

# Special topics
## Self developed widgets
### Color Chooser
## Multilanguage support
## Theme support
## Material Design Icons
## Responsive Design
## Multi-Device Support
