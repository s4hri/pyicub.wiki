# Welcome to the pyicub wiki!

## Typical usage

First of all, start the yarp and at least a simulation of iCub:

```
Console 1: yarpserver
Console 2: iCub_SIM
Console 3: yarprobotinterface --context simCartesianControl --config no_legs.xml
Console 4: iKinGazeCtrl --from configSim.ini
```

or just yarpserver and yarpmanager.

### Start the Python and import pyicub

In Python:
```python
import yarp
yarp.Network.init()
from pyicub import *
```

### Starting a connection
To iCub simulation (by default hard-coded as /icubSim)
```python
icub = iCub(ROBOT_TYPE.ICUB_SIMULATOR, logtype="DEBUG")
```
To an actual iCub:
```python
icub = iCub(ROBOT_TYPE.ICUB, logtype="DEBUG")
```

### Using the Position Controller

Create a controller by specifying which body part you are interested in:
```python
arm = icub.getPositionController(ICUB_PARTS.RIGHT_ARM)
```

Main robot parts and their configuration size:
```python
    HEAD = iCubPart("head", 6)
    FACE = iCubPart("face", 1)
    LEFT_ARM = iCubPart("left_arm", 16)
    RIGHT_ARM = iCubPart("right_arm", 16)
    TORSO = iCubPart("torso", 3)
    LEFT_LEG = iCubPart("left_leg", 6)
    RIGHT_LEG = iCubPart("right_leg", 6)
```
configuration size will be used to determine how many values must be in a vector.

```python
arm.move(target_joints=[10.06, 99.47, 5.31, 102.67, -13.50, -4.21], \
            req_time=1.0, \
            joints_list=[0, 1, 2, 3, 4, 5], \
            waitMotionDone=True)
```
