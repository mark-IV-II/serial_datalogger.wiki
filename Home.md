Welcome to the Serial Datalogger wiki!

This wiki is here to aid in utilising the application and its features.

## Summary
This project helps read and save data from a serial port (or USB) connected to an Arduino or other similar boards. The GUI is built using the PySide6 module.

Note: The drivers required for the device connected must be installed separately.

## How to use

* After connecting the board ( and installing drivers if not done already), open the application. All available Serial ports recognised by the OS will be listed inside the console and the **Ports** selector. 

* Select the required port from the **Ports** selector, the required baud rate from the **Baud Rate** selector, and desired file format from the **File format** selector.

* Click on the **Start** button to start logging. Similarly, the **Stop** button can be used to stop logging.

* All data logged, errors and other messages will be shown inside the embedded application console present right below the **Start** and **Stop** buttons.

* After stopping the recorded log can be saved to any desired location. The application will initiate a **Save As** dialog box when stopped.

For more details head to the features page linked below. Check out the [Releases](https://github.com/mark-IV-II/serial_datalogger/releases) page to download the latest application binary/executable.

![Default](https://user-images.githubusercontent.com/58716239/140868950-b121a30a-2ba2-45ac-9881-6bb466733035.png)


* [Features](https://github.com/mark-IV-II/serial_datalogger/wiki/Features)
* [Module documentation](https://github.com/mark-IV-II/serial_datalogger/wiki/Module-Documentation)
* [Binary and build from source](https://github.com/mark-IV-II/serial_datalogger/wiki/Binary-and-build-from-source)
* [Releases](https://github.com/mark-IV-II/serial_datalogger/releases)


