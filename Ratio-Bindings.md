# Overview
![image](https://user-images.githubusercontent.com/7032834/182056546-65f58e7a-75af-42bc-85ce-4e7438727dfe.png)

&nbsp;

### Reset Button
The reset button will remove any tracking binding data for that parameter.  
If you just wish to change the tracking input source then use the [Tracking Source](#tracking-source) dropdown

&nbsp;

### Tracking Source
Displays a list of tracking sources with a filter field at the top, if available you are highly recommended to use blendshapes with the `ft` prefix[¹](#1-ft-blendshapes-are-currently-not-available-for-the-vmc-protocol). They are there to ease the binding of tracking data. You can additionally bind to the position or rotation data of Bones.

![image](https://user-images.githubusercontent.com/7032834/182056685-5d5a2f57-cd6d-4fcf-b791-375ed30c1e8f.png)

Bones can be differentiated from blendshapes by the extra dropdown menu that they have,  
![image](https://user-images.githubusercontent.com/7032834/182056837-99583203-9bc1-4c36-ac40-f3de28ac9bc4.png)


#### Bone Data
 * The `X`, `Y` and `Z` entries for a bone correspond to the bone's position in 3D space, their range is infinite in every axis.
 * The `Roll`, `Pitch` and `Yaw` entries correspond to the [aircraft principal axes](https://en.wikipedia.org/wiki/Aircraft_principal_axes) of the bone, their range is from -180 to 180 degrees.

###### \[1\] `ft` blendshapes are currently not available for the VMC protocol

&nbsp;

### Inverse
Allows you to apply the inverted value of the tracking data, for example if your model was rigged so that the eye open/close was open at blendshape value 0, but open at value 1 inverse allows you to apply `ftEyeBlink(side)` without problems.

&nbsp;

### Dampening
The dampening value allows you to tell Inochi Session to automatically smoothen out the values your binding outputs, you can use this if your expression seems jarring. The higher the value the smoother and slower the transitions between tracking data points will be.

&nbsp;

### Tracking In
The Tracking In section allows you to specify which tracking input range you want to map to the parameter, for blendshapes this value should usually be `0..1`, but for some `ft` blendshapes, such as `ftEyeXLeft` or `ftEyeYRight` the range goes from `-1..1`.

For Bone Rotations you can can map the physical range (in angles) you want Inochi Session to register to your parameter. `-30..30` degrees is recommended to start with, you can adjust as needed from there.

&nbsp;

### Tracking Out
The Tracking Out section allows you to add some final offset to what range of the parameter the value will be applied to.  
For example a range of `0.5..1` will make so that the tracking data will always be half a blendshape or higher. You can also make the values more extreme by going outside the bounds of a blendshape (`0..1`) though you will rarely need to change this option.

&nbsp;

# Examples
![image](https://user-images.githubusercontent.com/7032834/182058118-9b34b6b8-ac08-43f6-84f1-d5c415cee779.png)  
_The ftEyeXRight in this case goes from -1 to 1, as such we set the input to be in that range._

&nbsp;

![image](https://user-images.githubusercontent.com/7032834/182058136-b99cf183-d5d1-487d-b5fd-69b8e6855772.png)  
_Here we use Tracking Out combined with Dampening to make the tracking more sensitive to blinking, you can use this technique if your tracking device won't let you close your eyes completely._