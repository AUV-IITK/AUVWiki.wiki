# Arduino Can't Access USB serial port

You need to add user to "dialout" group to upload code to an Arduino microcontroller over the USB or serial ports.
You can do it via terminal or start Arduino Permission Checker to do it automatically. I will judge you if you ask me how to start Arduino Permission Checker, just use the terminal:

    sudo adduser second_user dialout

Note: you must logout and login again before any group changes will take effect.