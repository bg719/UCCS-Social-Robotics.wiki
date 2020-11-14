*Author: [ancient-sentinel](https://github.com/ancient-sentinel)* - *Last Updated: 11/14/2020*

## SoftBank Resource Links:
* [Key Concepts](https://developer.softbankrobotics.com/nao6/naoqi-developer-guide/former-naoqi-framework/key-concepts#naoqi-overview)
* [Python API](https://developer.softbankrobotics.com/nao6/naoqi-developer-guide/sdks/python-sdk/naoqi-python-api)
* Python SDK: [Installation Guide](https://developer.softbankrobotics.com/nao6/naoqi-developer-guide/sdks/python-sdk/python-sdk-installation-guide) | [Tutorials](https://developer.softbankrobotics.com/nao6/naoqi-developer-guide/other-tutorials/python-sdk-tutorials#python-tutorials) | [Examples](https://developer.softbankrobotics.com/nao6/naoqi-developer-guide/other-tutorials/python-sdk-tutorials/python-sdk-examples)


## Installing the Python SDK on Mac

In order to install the NAOqi Python SDK on a Mac, perform the following steps:

1) If you do not already have [Python 2.7](https://www.python.org/downloads/release/python-2718/) installed for your local user, download and install it. DO NOT use the global copy that comes with macOS (`usr/bin/python`), instead use `usr/local/bin/python` once you've installed it.

2) Restart your Mac and hold down the `Command` and `R` keys as it reboots to boot into Recovery Mode. 

3) Login to your user account, then open `Terminal` by selecting `Utilities > Terminal` from the menu at the top left of the screen.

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

### Tips:

* Do not try to setup a PyCharm environment using the Python 2.7 interpreter and the NAO SDK. It causes issues with locating the environment variables you set previously and neither the Python console in PyCharm, nor running Python directly from Terminal will work.  



## "Hello, World!" using the Python SDK on Mac

*&lt; Put robot connection instructions here &gt;*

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
