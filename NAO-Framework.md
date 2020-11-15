*Author: [ancient-sentinel](https://github.com/ancient-sentinel)* - *Last Updated: 11/14/2020*

## SoftBank Resource Links:
* [Key Concepts](https://developer.softbankrobotics.com/nao6/naoqi-developer-guide/former-naoqi-framework/key-concepts#naoqi-overview)
* [Python API](https://developer.softbankrobotics.com/nao6/naoqi-developer-guide/sdks/python-sdk/naoqi-python-api)
* Python SDK: [Installation Guide](https://developer.softbankrobotics.com/nao6/naoqi-developer-guide/sdks/python-sdk/python-sdk-installation-guide) | [Tutorials](https://developer.softbankrobotics.com/nao6/naoqi-developer-guide/other-tutorials/python-sdk-tutorials#python-tutorials) | [Examples](https://developer.softbankrobotics.com/nao6/naoqi-developer-guide/other-tutorials/python-sdk-tutorials/python-sdk-examples)


## Installing the Python SDK on Mac

In order to install the NAOqi Python SDK on a Mac, perform the following steps:

1) If you do not already have [Python 2.7](https://www.python.org/downloads/release/python-2718/) installed for your local user, download and install it. DO NOT use the global copy that comes with macOS (`usr/bin/python`), instead use `usr/local/bin/python` once you've installed it.

2) Restart your Mac and hold down the `Command` and `R` keys as it reboots to boot into Recovery Mode. 

3) Login to your user account, then open `Terminal` by selecting `Utilities > Terminal` from the title bar menu at the top left of the screen.

4) Run the following command:
```
csrutil disable
```

5) Restart your Mac again, letting it boot normally. Login again once booted.

6) Download the [latest release](https://www.softbankrobotics.com/emea/en/support/nao-6/downloads-softwares) of the NAOqi Python SDK for Mac.

7) Extract the `.tar` file and move it wherever you would like to keep it on your file system.

8) Right click on the NAOqi SDK folder, then press the `Option` key. Click the `Copy "lib" as Pathname"` option. 

9) Open `Terminal` and look at the top of the window to see if you are running a `bash` or `zsh` shell.

10) Run the following commands if you are using a `zsh` shell. For a `bash` shell, run the same commands replacing `.zshenv` with `.bash_profile`. Also replace `<paste_sdk_path>` in each command by pasting (`Command` and `V`) the SDK path you copied previously.  
```
echo "export PYTHONPATH=<paste_sdk_path>/lib/python2.7/site-packages" >> ~/.zshenv
```
```
echo "export DYLD_LIBRARY_PATH=<paste_sdk_path>/lib" >> ~/.zshenv
```
```
echo "export QI_SDK_PREFIX=<paste_sdk_path>" >> ~/.zshenv
```

11) Go to `System Preferences > Security and Privacy` on your Mac and select the `Privacy` tab. Scroll down to `Developer Tools` and make sure the checkbox next to `Terminal` in the list on the right is selected. 

12) Run the following commands to start Python:
```
cd /
```
```
./usr/local/bin/python
```

13) In Python, run:
```
import naoqi
```
If you don't get any error messages, then you have successfully installed the SDK. 

14) Exit Python and close your `Terminal` window. Repeat steps 2-4, but run the following command instead:
```
csrutil enable
```

15) Restart your Mac normally and you're all done!

*See also [Setup PyCharm on Mac](#Setup-PyCharm-on-Mac)*


## "Hello, World!" using the Python SDK on Mac

&lt;*Put robot connection instructions here*&gt;

Once you have the IP address of the robot, open `Terminal` and run the following commands (assuming you followed the installation tutorial above).

1) Go to your root directory and open a new Python IDLE window:
```
cd /
```
```
./usr/local/bin/python -m idlelib.idle
```

2) In IDLE, import the NAO SDK:
```py
import naoqi
```
If you don't get any errors from running this command, proceed to the next step. If you get an error saying that the `naoqi` module cannot be found, run the following commands to see your environment variables:
```py
import os
print(os.environ)
```
If the values for `PYTHONPATH`, `DYLD_LIBRARY_PATH`, and `QI_SDK_PREFIX` don't point to the location of the Python SDK in your file system, close IDLE and redo steps 2-4 from the [installation guide](#Installing-the-Python-SDK-on-Mac) to set your environment variables, then start at step 1 again.

3) Import the `ALProxy` module:
```py
from naoqi import ALProxy
```

4) Connect to the `ALTextToSpeech` module:
```py
tts = ALProxy("ALTextToSpeech", "<IP of your robot>", 9559)
```

5) Make the robot say "Hello world!":
```py
tts.say("Hello, world!")
```

6) Connect to the `ALMotion` module:
```py
motion = ALProxy("ALMotion", "<IP of your robot>", 9559)
```

7) Walk forward half a meter:
```py
motion.moveInit()
motion.moveTo(0.5, 0, 0)
```

## Setup PyCharm on Mac

1) In the `New Project` setup dialog window, expand the `Python Interpreter` section and select the `Existing interpreter` option. Click the three dots to the right of the `Interpreter` selection dropdown to open the `Add Python Interpreter` dialog. 

2) In the `Add Python Interpreter` dialog window, click the three dots to the right of the `Interpreter` selection dropdown at the top to open the `Select Python Interpreter` dialog window. 

3) In the path entry field enter: `/usr/local/bin/python` and click `OK`.

4) Finish setting up your project's settings.

5) Once the project opens, select `PyCharm > Preferences` from the title bar menu at the top of the screen.

6) In the `Preferences` dialog window, expand the `Project: <your-project-name>` section, then select `Python Interpreter`. 

7) Click the settings/gear icon to the right of the interpreter name and then select `Show All...` from the drop down menu to open the `Python Interpreters` dialog window.

8) Click the `Show paths for the selected interpreter` button at the bottom of the interpreter list (the button looks like a directory tree diagram) to open the `Interpreter Paths` dialog window.

9) Click the `+` button and add `<path-to-NAO-sdk>/lib/python2.7/site-packages`, then click `OK` on each dialog until you get back to the project.

10) In the `Python Console` try running:
```py
import naoqi
```
If you don't get any errors, then you're all done. 

If a window pops up warning that the safety of one or more of the modules cannot be verified, then you'll need to add PyCharm to your list of `Developer Tools` in your `Security and Privacy` settings. To do so:
* Open up your `System Preferences`, then go to `Security & Privacy`. 

* Click on the `Privacy` tab and scroll down to the `Developer Tools`. You must sign in with administrator credentials in order to change these settings. 

* Once signed in, click the `+` icon and navigate to your `Applications` directory. Once there, select `PyCharm`. You will be prompted to restart PyCharm after doing so in order for the settings to take effect. 

You should now be able to import the `naoqi` module.
