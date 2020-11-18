*Author: [ancient-sentinel](https://github.com/ancient-sentinel)* - *Last Updated: 11/17/2020*

## Linux
> *For instructions on connecting to the robot and getting its IP address see [[Using the Robot Settings Application]].*

*&lt;Instructions Pending&gt;*

> *See also: [[Installing the NAO Python SDK on Linux|Getting Started: NAO Framework#Installing-the-Python-SDK-on-Linux]], [[Setup PyCharm on Linux|Setup PyCharm#Linux]]*

&nbsp;

## Mac
> *For instructions on connecting to the robot and getting its IP address see [[Using the Robot Settings Application]].*

Once you have the IP address of the robot, open `Terminal` and run the following commands (assuming you followed the [[installation tutorial|Getting Started: NAO Framework#Installing-the-Python-SDK-on-Mac]]).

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
If the values for `PYTHONPATH`, `DYLD_LIBRARY_PATH`, and `QI_SDK_PREFIX` don't point to the location of the Python SDK in your file system, close IDLE and redo steps 2-4 from the [[installation guide|Getting Started: NAO Framework#Installing-the-Python-SDK-on-Mac]] to set your environment variables, then start at step 1 again.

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

> *See also: [[Installing the NAO Python SDK on Mac|Getting Started: NAO Framework#Installing-the-Python-SDK-on-Mac]], [[Setup PyCharm on Mac|Setup PyCharm#Mac]]*

&nbsp;

## Windows
> *For instructions on connecting to the robot and getting its IP address see [[Using the Robot Settings Application]].*

*&lt;Instructions Needed&gt;*

> *See also: [[Installing the NAO Python SDK on Windows|Getting Started: NAO Framework#Installing-the-Python-SDK-on-Windows]], [[Setup PyCharm on Windows|Setup PyCharm#Windows]]*