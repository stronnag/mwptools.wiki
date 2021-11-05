# INAV 4.0 Multi-Mission Support

## Overview

In inav 4.0, the FC will support "multi-missions", that is allowing the user to upload and store multiple missions.

The mission to be executed may be set when the mission set is uploaded, or selected by OSD command.

## mwp support

The means by which this function is provided by the FC is quite ugly but expedient; it's hard to see how else it could have been implemented.

In general and in summary, the functionality allows multiple missions to exist in a single "mission file" and either one or all of those mission can be uploaded to the FC.

When a "multi-mission" set is downloaded from the FC, mwp will set the active mission to that set as active in the FC.

When a "multi-mission" set is uploaded to the FC, mwp will set the active FC mission to its active mission.

Until further notice, multi-mission support is only in the development branch.


## mwp changes

### Top Bar

The top bar how includes an "Active Mission" item. This always has mission 1 (the legacy mission) and offers "New", allowing multiple missions to be maintained in one mwp session.

![top_bar](images/mm_top_bar.png)

### Open Mission file

The file open dialog has a preview pane that displays the missions in a multi-mission file. The user can select the mission to be the active mission.

![open_file](images/mm_open.png)

### Multi-Mission Manager

The **Edit** menu has a **Multi Mission Manager** option. This allows the user to delete one or more missions from a multi-mission scenario.

![open_file](images/mm_manager.png)


## Legacy

mwp still supports prior FC firmware, including MW. It is a bug if this is not the case.

## Caveat

This is all quite novel and has required some significant changes in mwp; don't be suprised if stuff breaks;
