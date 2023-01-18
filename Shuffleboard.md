https://docs.wpilib.org/en/stable/docs/software/dashboards/shuffleboard/index.html
You can start Shuffleboard in one of four ways:

You can automatically start it when the Driver Station starts by setting the “Dashboard Type” to Shuffleboard in the settings tab as shown in the picture above.

You can run it by double-clicking the Shuffleboard icon in the YEAR WPILib tools folder on the Windows Desktop.

You can start from with Visual Studio Code by pressing Ctrl+Shift+P and type “WPILib” or click the WPILib logo in the top right to launch the WPILib Command Palette. Select Start Tool, then select Shuffleboard.

You can run it by double-clicking on the shuffleboard.XXX file (where XXX is .vbs on Windows and .py on Linux or macOS) in ~/WPILib/YYYY/tools/ (where YYYY is the year and ~ is C:\Users\Public on Windows). This is useful on a development system that does not have the Driver Station installed such as a macOS or Linux system.

You can start it from the command line by typing the command: shuffleboard on Windows or python shuffleboard.py on macOS or Linux from ~/WPILib/YYYY/tools directory (where YYYY is the year and ~ is C:\Users\Public on Windows). This is often easiest on a development system that doesn’t have the Driver Station installed.

The easiest way to get data displayed on the dashboard is simply to use methods in the SmartDashboard class.

Displaying values in normal operating mode (autonomous or teleop)[](https://docs.wpilib.org/en/stable/docs/software/dashboards/shuffleboard/getting-started/shuffleboard-displaying-data.html#displaying-values-in-normal-operating-mode-autonomous-or-teleop)
Java
protected void execute() {
    SmartDashboard.putBoolean("Bridge Limit", bridgeTipper.atBridge());
    SmartDashboard.putNumber("Bridge Angle", bridgeTipper.getPosition());
    SmartDashboard.putNumber("Swerve Angle", drivetrain.getSwerveAngle());
    SmartDashboard.putNumber("Left Drive Encoder", drivetrain.getLeftEncoder());
    SmartDashboard.putNumber("Right Drive Encoder", drivetrain.getRightEncoder());
    SmartDashboard.putNumber("Turret Pot", turret.getCurrentAngle());
    SmartDashboard.putNumber("Turret Pot Voltage", turret.getAverageVoltage());
    SmartDashboard.putNumber("RPM", shooter.getRPM());
}


Numeric types such as char, int, long, float or double call SmartDashboard.putNumber(“dashboard-name”, value).

String types call SmartDashboard.putString(“dashboard-name”, value)

Boolean types call SmartDashboard.putBoolean(“dashboard-name”, value)

To set the display type right-click on the tile and select “Show as…”. You can choose display types from the list in the popup menu.

Enable Test Mode in the Driver Station by clicking on the “Test” button and setting “Enable” on the robot. When doing this, Shuffleboard will display the status of any actuators and sensors used by your program organized by subsystem.

For these cases the values can be dragged onto a pane from NetworkTables view under Sources on the left side of the window. Choose the value that you want to display and just drag it to the pane and it will be automatically created with the default type of widget for the data type.

Any stream that is running using the CameraServer API can be viewed in a camera stream widget.

Alternatively the stream can also be placed on the dashboard by right-clicking on the stream in the Sources list and selecting “Show as: Camera Stream”.

When dragging you can only place widgets on grid squares and the size of the grid will effect the resolution of your display. When dragging a red or green outline will be displayed. Green generally means that there is enough room at the current location to drop the widget and red generally means that it will overlap or be too big to drop

To see what the possible displays are for any widget, right-click on the widget and select the “Show as…” and from the popup menu, choose the desired type. The boolean value has only two possible values (true/false) it can be shown as a boolean box (the red/green color), or text, or a toggle button or toggle switch. The. number value can be displayed as a graph, number bar, number slider, dial, text, or a voltage view depending on the context of the value. You can change the appearance of a widget such as the range of values represented, colors or some other visual element. In cases where this is possible right-click on the widget and select “Edit properties” from the popup menu. In this boolean value widget shown below, the widget title, true color and false color can all be edited.

A list can be created by: 1. Right-clicking on the first tile that should go into the list. 2. Select the “Add to new layout…” option from the popup menu. 3. A new list will be created called “List” and the tile will be at the top of it. Notice that tiles in lists do not have the window title at the top, but instead have the text that was in the window title.Add tiles to a list layout by: 1. identify the list and the tile to be added. 2. Drag the new tile onto the list. 3. The tile will be added to the list. If there is no room as the list is currently sized, the tile will be added off the end of the list and a vertical scrollbar will be added if it’s not already there. Tiles in a list can be rearranged by right-clicking on the tile to be moved and selecting:

“Move up” to move the tile before the previous tile

“Move down” to move the tile after the next tile

“Send to top” to move the tile to the top of the list

“Send to bottom” to move the tile to the bottom of the list

“Remove from list” to delete the tile from the list.

You can control which data from NetworkTables or other sources appears in each of your tabs using the auto-populate options described later in this article.

When you open Shuffleboard for the first time there are two tabs, labeled SmartDashboard and LiveWindow. These correspond to the two views that SmartDashboard had depending on whether your robot is running in Autonomous/Teleop or Test mode. On the SmartDashboard tab all the values that are written using the SmartDashboard.putType() set of methods. On the LiveWindow tab all the autogenerated debugging values are shown.

You can add additional tabs by clicking on the plus(+) symbol just to the right of the last tab. Once you create a new tab you can set the label by double-clicking on the label in the tab and editing it. 

Since tabs are generated based on the relevant [NetworkTable](https://docs.wpilib.org/en/stable/docs/software/frc-glossary.html#term-NetworkTables), it is not possible to permanently delete them without deleting the table.

One of the most powerful features with tabs is to have them automatically populate new values based on a source prefix that is supplied in the tab Preferences pane. In the above example the Preferences pane has a Source prefix of “SmartDashboard/Shooter” and Auto populate is turned on.

The Tile size in the Tab preferences overrides any global settings in the Shuffleboard preferences. In addition, you can specify the padding between the drawing in the widget and the edge of the of the widget. If you program user interfaces these parameters are usually referred to as horizontal and vertical gap (hgap, vgap).

Currently there is no way to easily move widgets between tabs without deleting it from one tab and dragging the field from the sources hierarchy on the left into the new pane

To create a graph, choose a numeric value and right-click in the heading and select “Show as…” and then choose graph

For related values it is often desirable to show multiple values on the same graph. To do that, simply drag additional values from the NetworkTables source view (left side of the Shuffleboard window) and drop it onto the graph and that value will be added as shown below.

In addition to setting the visible time in the 'Edit properties' the graph can selectively turn sources on and off by turning the switch on and off for each of the sources shown in the properties window

If a new recording is desired, such as when a new piece of code or mechanical system is being tested, stop the current recording if it is running, and click the record button

Shuffleboard recordings are in a custom binary format for efficiency. To analyze recorded data without playing it back through the app, Shuffleboard supports data converters to convert the recordings to an arbitrary format. Only a simple CSV converter is shipped with the app, but teams can write custom converters and include them in Shuffleboard plugins.

Converted recordings will be generated in the ~/Shuffleboard/recordings directory, but can be manually selected with the “Change” button.

You can save your layout using the File / Save and File / Save as… menu options. The preferences window has options to cause the previous layout to be automatically applied when Shuffleboard starts. In addition, Shuffleboard will display a “Save layout” window to remind you to save the layout on exit, if the layout has changed

Bugs, issues, and feature requests can be added on the Shuffleboard GitHub page by creating an issue. 

Sample plugin projects that can be used for additional custom widgets and themes can be found on the [Shuffleboard GitHub page](https://github.com/wpilibsuite/shuffleboard/tree/main/example-plugins).

Creating a new tab
JavaC++
ShuffleboardTab tab = Shuffleboard.getTab("Tab Title");

Selecting a tab[](https://docs.wpilib.org/en/stable/docs/software/dashboards/shuffleboard/layouts-with-code/using-tabs.html#selecting-a-tab)
JavaC++
Shuffleboard.selectTab("Tab Title");

JavaC++
Shuffleboard.getTab("Numbers")
     .add("Pi", 3.14);
If data needs to be updated (for example, the output of some calculation done on the robot), call getEntry() after defining the value, then update it when needed or in a periodic function

Analogous to SmartDashboard.putData, any Sendable object (most sensors, motor controllers, and SendableChoosers) can be added to any tab

Java
Shuffleboard.getTab("Tab Title")
     .add("Sendable Title", mySendable);

Call withWidget after add in the call chain:

JavaC++
Shuffleboard.getTab("Drive")
 .add("Max Speed", 1)
 .withWidget(BuiltInWidgets.kNumberSlider) // specify the widget here
 .getEntry();
In this example, we configure the “Max Speed” widget to use a slider to modify the values instead of a basic text field

Widgets can be specified by name; however, names are case- and whitespace-sensitive (“Number Slider” is different from “Number slider” and “NumberSlider”). For this reason, it is recommended to use the built in widgets class to specify the widget instead of by raw name. However, a custom widget can only be specified by name or by creating a custom WidgetType for that widget.

Call withSize and withPosition to set the size and position of the widget in the tab.

