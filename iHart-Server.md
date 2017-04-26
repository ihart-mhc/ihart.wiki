A general overview of how the iHart server functions is available [on the main website](http://ihart-mhc.github.io/software/).

# Server structure

The server is structured in the following way:

![A diagram of how the classes in the iHart server interact](http://ihart-mhc.github.io/about/pics/TechSketch.png)

## SocketHandler -- [socket_handler.py](https://github.com/ihart-mhc/ihart/blob/master/server/src/socket_handler.py)
- Manages the connections to client applications. Creates one server socket that currently accepts up to 10 incoming client connections. Defaults to localhost:5204.
- The socket server is created by `Server.startMainServer()`. In the main while loop, the server socket checks for any new incoming connections and sends the current information to its connected clients.
- Method `checkIncomingConnections` accepts any new clients trying to connect.
- Method `sendInformation` sends the specified message (which is formulated by Data.createInformationString()) to all clients, and removes any defunct clients that have disconnected.


## AreaOfInterest -- [area_of_interest.py](https://github.com/ihart-mhc/ihart/blob/master/server/src/area_of_interest.py)
- Represents a box drawn on the camera window that specifies that the user only cares about motion/faces when they occur inside that area.
- No data is sent unless there is at least one area of interest. You can have as many as you want. A large area of interest that encapsulates (most of) the video feed is created automatically when you start the server.

## Blob -- [blob.py](https://github.com/ihart-mhc/ihart/blob/master/server/src/blob.py)
- Represents either motion or a face. Stores the coordinates of the rectangle that encapsulates the area.
- Methods `updateEndingBoundaries` and `updateWH` are used when initializing the area of interest (you can pass in any combination of 4 or more of the following: top left, top right, bottom left, bottom right, width, height; the excluded fields will be calculated from the given ones).
- Method `overlap` checks whether or not this Blob intersects with another Blob, given the specified `withinAmount`. Larger `withinAmount`s lead to more of a chance of intersection, and are specified by a slider in the control window.
- Method `scaleXYWH` returns the coordinates of the Blob, scaled to the `newWidth` and the `newHeight` (relative to the client program?), without modifying the Blob’s actual fields.

## Data -- [data.py](https://github.com/ihart-mhc/ihart/blob/master/server/src/data.py)
- Responsible for:
    - Storing data for the server
    - Formatting Blob data into strings (that are sent via the SocketHandler to clients)
    - Updating the GUI
- Data storage:
    - Method `editBounds` take a Blob that overlaps the boundaries of an area of interest and returns a cropped Blob that fits entirely within the area of interest.
- Serializing information:
    - Method `createAreaString` serializes the given `areaOfInterest` into a string. The serialization format is currently JSON.
- GUI:
    - Method `createGUI` creates the main GUI windows: the video feed, motion feed, and control panel. This is called by `Server.createGUI()`, which in turn is called from `Server.startMainServer()` after setup is finished.
    - Methods `drawAreasOfInterest`, `drawFaces`, and `drawMotion` all draw boxes on the video feed that outline the specified object.
    - Method `updateVideoAndGUI` is called by `Server.updateGUI()` and calls `updateVideo`. This retrieves the latest video feed from OpenCV and passes it back to be shown in the video window.
    - Method `mouseClicked` responds to mouse clicks by either creating an area of interest (left mouse button) or removing one (right mouse button). It’s set as the mouse click callback when the data object creates the main server GUI.
    - Method `updateTrackbars` similarly responds to user interaction with the control panel trackbars. Each trackbar has this method set as its callback for when the value is changed.

## Server -- [server.py](https://github.com/ihart-mhc/ihart/blob/master/server/src/server.py)
- Main controller for the server; initializes the program and runs the main loop. Responsible for some/most of the integration with OpenCV.
- When created, reads from a config file and either automatically starts the main server or shows the start window (choose which camera to use &etc).
- Method `detectMotion` creates the black-and-white pixel threshold that is displayed in the motion window, and applies some of the preferences specified by the control window (and/or the config file). It next calls `editDetectedMotion` to turn the raw information into Blob objects; this calls `mergeOverlappingMotion` to merge any Blobs that overlap.
- Methods `detectFaces` and `editFaces` do pretty much the same as the above.
- Method `startMainServer` creates the Data and SocketHandler instances, and creates the GUI (which currently just calls `Data.createGUI()`). It then calls `run()`.
- Method `decideCameraTrackbars` is the callback for when the trackbars in the startup window change.
- Method `run` is the main loop for the program.

## Utility Methods -- [utility.py](https://github.com/ihart-mhc/ihart/blob/master/server/src/utility.py)
- `resource_path` gets the absolute path to a resource and should be used when referencing any external files (such as the help images and the face detection XML file).