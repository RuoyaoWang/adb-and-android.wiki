Welcome to the adb-and-android wiki!
1. First, let's install the android-adb-windows
 * download the ADB installation package and install
 * click the SDK Manager, then choose tools and API. Eg: I choose the android 9.0
 * open the Control Panel, set environment variables. create a new variable named ANDROID-HOME, the value is your installation path. Add 2 variable "tools" and "platform-tools" in "path". I can find this two variable in adb fold.
2. Second, we are supposed to confirm that the adb has installed on our PC.
 * open the cmd, input "adb". if the cmd show a lot of information like adb version; installation path etc, that means we have install the ADB successfully.
3. Third, connect the android cell phone and PC
 * first of all, use USB link the phone and PC. 
 * secondly, control the phone. open the system and click developer options, allow the adb control the phone.
 * finally, confirm the cell phone allow the PC access the system. input "adb devices" in the cmd, it will show the list of devices attached and a series of number and alphabet. 