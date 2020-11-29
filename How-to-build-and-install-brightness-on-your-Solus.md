0. Make sure you have added the _System Tray_ app
1. Install Java Development Kit 11: Search `openjdk-11` in the repo<br>
1.1 **Beware!** This "installation" does not work out of the box. Read the Help Center to fix that
2. Install Apache Maven: Search `apache-maven` in the repo
3. Create a folder in your home directory, e.g. `install`
4. In the project page hit the green _Code_ button and select _Download ZIP_
5. Unzip the file into folder _install_. You will get folder _brightness-master_
6. Go to folder _brightness-master_ and open a terminal
7. Invoke `mvn install`. You (hopefully) will see _BUILD SUCCESS_
8. Go to folder _target_
9. You should now have _brightness-1.0.0.jar_
10. Invoke `java -jar brightness-1.0.0.jar`
11. You should now see ![brightness36.png](https://github.com/KibuKuhn/brightness/blob/master/brightness36.png) in the system tray
12. Right-click on the icon to open the settings menu
13. Click _Help_ to open the help menu
14. Click _Exit_ to exit the app
15. Uninstall maven (in case you don't need it for something else)
16. Create a folder _brightness_ e.g. in your home directory
17. Copy _brightness-1.0.0.jar_, _run.sh_, _brightness36.png_, _brightness36_filled.png_ into this folder 
17. Delete folder _install_

**Create a starter**
1. Install _alacarte_ from the repo
2. Select a menu and create a new entry
3. Under _Command_ select path to _run.sh_ in the _brightness_ folder
4. Select _brightness36.png_ (or _brightness36_filled.png_ in case you have a dark theme) in the _brightness_ folder as application icon
5. Press OK
6. Best you let start the app automatically when you log in



