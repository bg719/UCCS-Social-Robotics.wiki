*Author: [ancient-sentinel](https://github.com/ancient-sentinel)* - *Last Updated: 11/17/2020*

## On This Page:
* Installing the Python SDK on [Linux](#Installing-the-Python-SDK-on-Linux) | [Mac](#Installing-the-Python-SDK-on-Mac) | [Windows](#Installing-the-Python-SDK-on-Windows)
* Installing Robot Settings for [Linux](#Installing-Robot-Settings-on-Linux) | [Mac](#Installing-Robot-Settings-on-Mac) | [Windows](#Installing-Robot-Settings-on-Windows)

## SoftBank Resource Links:
* [Key Concepts](https://developer.softbankrobotics.com/nao6/naoqi-developer-guide/former-naoqi-framework/key-concepts#naoqi-overview)
* [Python API](https://developer.softbankrobotics.com/nao6/naoqi-developer-guide/sdks/python-sdk/naoqi-python-api)
* Python SDK [Installation Guide](https://developer.softbankrobotics.com/nao6/naoqi-developer-guide/sdks/python-sdk/python-sdk-installation-guide) | [Tutorials](https://developer.softbankrobotics.com/nao6/naoqi-developer-guide/other-tutorials/python-sdk-tutorials#python-tutorials) | [Examples](https://developer.softbankrobotics.com/nao6/naoqi-developer-guide/other-tutorials/python-sdk-tutorials/python-sdk-examples)

&nbsp;

## Installing the Python SDK on Linux

> *NOTE: For best results, use a Ubuntu 16.04 Linux distribution.*

Before you begin, ensure your system is up to date and that you've installed Python 2.7. If you've already done so, you can move on to step 1, otherwise, open a Terminal (`Ctrl`+`Alt`+`T`) and run the following commands:

Update your system
```
sudo apt-get update
```

Install Python
```
sudo apt-get install python
```

Install Pip
```
sudo apt-get install python-pip
```
> *Answer Y (yes) when asked whether you wish to continue.*

Install IDLE
```
sudo apt-get install idle
```

In order to install the NAOqi Python SDK on Linux, perform the following steps:

1) Download the [latest release](https://www.softbankrobotics.com/emea/en/support/nao-6/downloads-softwares) of the NAOqi Python SDK for Linux.

2) Extract the folder to the `Downloads` directory. Rename the extracted folder to `pynaoqi` at this point if you wish (if you do not rename the folder, simply use  the default or your own folder name in place of `pynaoqi` in subsequent instructions). 

3) Open a new Terminal and move the folder to the `/usr/lib` directory. You will be prompted for your administrator password after running the following command:
```
sudo mv ~/Downloads/pynaoqi /usr/lib/pynaoqi
```

4) From your home directory (you can ensure you are there by running `cd ~` ) open your `.bashrc` for editing:
```
nano .bashrc
```

5) At the bottom of your `.bashrc` add the following lines:
```
export PYTHONPATH=${PYTHONPATH}:/usr/lib/pynaoqi/lib/python2.7/site-packages
export QI_SDK_PREFIX=/usr/lib/pynaoqi
```
> Press `Ctrl`+`X` to close the file and answer Y (yes) to save your changes.

6) Restart your machine and log back in.

7) Open a new Terminal and open IDLE by running:
```
idle
```

8) Attempt to import the Python SDK to verify that you've succeeded:
```py
import naoqi
```

If you don't get any error messages, then you have successfully installed the SDK. 

If you receive an error message saying that the `naoqi` module cannot be found, run the following commands in IDLE:
```py
import os
print(os.environ["PYTHONPATH"])
print(os.environ["QI_SDK_PREFIX"])
```
Check the paths that are printed to ensure they match the paths given in step 5 and fix them in your `.bashrc` if they do not.

**Next step: [Installing Robot Settings on Linux](#Installing-Robot-Settings-on-Linux)**

> *See also [["Hello, World!" using Python SDK on Linux|"Hello, World!" using Python SDK#Linux]], [[Setup PyCharm on Linux|Setup PyCharm#Linux]]*

&nbsp;

## Installing the Python SDK on Mac

In order to install the NAOqi Python SDK on a Mac, perform the following steps:

1) If you do not already have [Python 2.7](https://www.python.org/downloads/release/python-2718/) installed for your local user, download and install it. DO NOT use the global copy that comes with macOS (`usr/bin/python`), instead use `usr/local/bin/python` once you've installed it.

2) Restart your Mac and hold down the `Command` and `R` keys as it reboots to boot into Recovery Mode. 

3) Login to your user account, then open Terminal by selecting `Utilities > Terminal` from the title bar menu at the top left of the screen.

4) Run the following command:
```
csrutil disable
```

5) Restart your Mac again, letting it boot normally. Login again once booted.

6) Download the [latest release](https://www.softbankrobotics.com/emea/en/support/nao-6/downloads-softwares) of the NAOqi Python SDK for Mac.

7) Extract the `.tar` file and move it wherever you would like to keep it on your file system.

8) Right click on the NAOqi SDK folder, then press the `Option` key. Click the `Copy "lib" as Pathname"` option. 

9) Open Terminal and look at the top of the window to see if you are running a `bash` or `zsh` shell.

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

12) Run the following commands in Terminal to start Python:
```
cd /
```
```
./usr/local/bin/python
```

13) In Python, run:
```py
import naoqi
```
If you don't get any error messages, then you have successfully installed the SDK. 

If you receive an error message saying that the `naoqi` module cannot be found, run the following commands:
```py
import os
print(os.environ["PYTHONPATH"])
print(os.environ["DYLD_LIBRARY_PATH"])
print(os.environ["QI_SDK_PREFIX"])
```
Check the paths that are printed to ensure they match the paths given in step 10 and repeat step 10 to fix them if they do not.

14) Exit Python and close your Terminal window. Repeat steps 2-4, but run the following command instead:
```
csrutil enable
```

15) Restart your Mac normally and you're all done!

**Next step: [Installing Robot Settings on Mac](#Installing-Robot-Settings-on-Mac)**

> *See also [["Hello, World!" using Python SDK on Mac|"Hello, World!" using Python SDK#Mac]], [[Setup PyCharm on Mac|Setup PyCharm#Mac]]*

&nbsp;

## Installing the Python SDK on Windows
*&lt;Instructions Needed&gt;*

**Next step: [Installing Robot Settings on Windows](#Installing-Robot-Settings-on-Windows)**

> *See also [["Hello, World!" using Python SDK on Windows|"Hello, World!" using Python SDK#Windows]], [[Setup PyCharm on Windows|Setup PyCharm#Windows]]*

&nbsp;

## Installing Robot Settings on Linux

1) Download the [latest Robot Settings version](https://www.softbankrobotics.com/emea/en/support/nao-6/downloads-softwares) for Linux.

2) Open a new Terminal and run the following commands:
```
cd ~/Downloads
```
```
sudo chmod +x robot-settings-<your-version>-linux64-setup.run
```
> *You will be prompted for your administrator password to run this command.*
```
./robot-settings-<your-version>-linux64-setup.run
```
3) Follow the installer instructions to finish installing the application.

**Next step: [[Using the Robot Settings Application]]**

&nbsp;

## Installing Robot Settings on Mac

1) Download the [latest Robot Settings version](https://www.softbankrobotics.com/emea/en/support/nao-6/downloads-softwares) for Mac.

2) Open the installer from your `Downloads` directory and follow the installer instructions to finish installing the application.

**Next step: [[Using the Robot Settings Application]]**

&nbsp;

## Installing Robot Settings on Windows

1) Download the [latest Robot Settings version](https://www.softbankrobotics.com/emea/en/support/nao-6/downloads-softwares) for Windows.

2) Open the installer from your `Downloads` directory and follow the installer instructions to finish installing the application.

**Next step: [[Using the Robot Settings Application]]**

&nbsp;