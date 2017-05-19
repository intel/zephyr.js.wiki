### Welcome to the ZJS Hackathon! ###

We suggest you begin by working through one or more of the following exercises. See below for resources that can help you.

### Preparing your development environment ###
Your Arduino 101 has been preloaded with a ZJS "ide" image. This provides a default set of APIs (namely AIO,  Buffer, Console, Events, Filesystem, GPIO, Grove LCD, I2C, PME, PWM, Sensor, and Timers).

See [ashell connect instructions](https://github.com/01org/zephyr.js/blob/master/docs/ashell.md#connect) to add udev rules on Linux or install drivers on Windows (Mac shouldn't need anything special).

Consult the rest of the [ashell instructions](https://github.com/01org/zephyr.js/blob/master/docs/ashell.md) for more information.

### Connecting the WebIDE to your device ###
Plug your Arduino 101 into your PC with the USB calbe. About seven seconds after you give it power, the bootloader will time out and the device will start advertising itself as a WebUSB device. If you have Chrome open on Linux or Mac, it will display a notification that a WebUSB device has been found. If you click on the notification, it will open the WebIDE URL. (On Windows, this notification doesn't work. You will need to manually go to [https://01org.github.io/zephyrjs-ide](https://01org.github.io/zephyrjs-ide).)

Click the "Let's get started" button and then click Connect near the top left. Choose your device from the list and after a few seconds you should see some help commands appear in the Console pane (lower right). Now you're ready to edit code and click Run (top right of code pane) to push the code to the device and run it. This takes about two seconds. Eventually your device will probably get wedged for one reason or another. Just click the blue Master Reset button, wait seven seconds and reconnect from the IDE. (Just dismiss the WebUSB notification if you get one.)

### Exercises ###


### Resources ###

