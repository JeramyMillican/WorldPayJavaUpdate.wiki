Welcome to the WorldPayJavaUpdate wiki!

Program: This program once installed will create a Windows Task to run every Tuesday at 12:00pm to check for updates to Java and copy the additional rxtxserial.dll and security settings to allow Java to work properly for the WorldPay virtual terminal in Internet Explorer.

Installer:

1. Closes any open instances of Internet Explorer as Java cannot update if it is open
2. Closes any open instances of Java update checker to allow the update to complete
3. Removes any old versions of Java
4. Copies the updater program to local machine
5. Deletes any previous Windows tasks scheduled for this program if they exist
6. Create new Windows task to set the installer to run every Tuesday at 12:00pm via the JavaUpdate.xml file. The days and times can be changed by changing this file and recompiling the installer or updating the task in Windows task scheduler.
7. Runs JavaUpdater.exe program to ensure that the latest version is installed.

Compiling Installer: 

Installer is compiled with Advanced bat to exe convertor Pro v2.91 with the below embeded files: 
1. JavaUpdate.xml (task settings) 
2. JavaUpdater.exe (update program)

Update Program:

1. Closes any open instances of Internet Explorer as Java cannot update if it is open
2. Closes any open instances of Java update checker to allow the update to complete
3. Starts a Ninite.com installer for Java with an AutoIT script to run it as silently as possible. The program will start minimized and automatically close when complete.
4. Copies rxtxSerial.dll to C:\Java\jre\bin%version% where version is the latest installed version.
5. Copies rxtxSerial.dll to C:\Program Files (x86)\Java%version\bin if bin file exists where version is the latest installed version for 32-bit Java.
6. Copies rxtxSerial.dll to C:\Program Files\Java%version\bin if bin file exists where version is the latest installed version for 64-bit Java.

Compiling update program: 
Installer is compiled with Advanced bat to exe convertor Pro v2.91 with the below embeded files: 
1. Ninite.exe (www.ninite.com installer for Java) 
2. Ninite-Silent.exe (AutoIt script to run Ninite.exe silently) 
3. ruleset.xml (Java security settings to allow WorldPay to open correctly) 
4. rxtxserial.dll (dll extension to allow USB magnetic strip reader to input data directly into the virtual terminal)
