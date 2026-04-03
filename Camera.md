## General Information
### Loading the component
```lua
local CameraModule = require(path.to.rbxImmersion.script).Camera
```


## Methods
`CameraModule.Get()` Initializes the script  

`CameraController:Breath(intensity: number, duration: number)` Breathing effect on the camera by changing the FOV. Intensity describes the FOV the camera is set to, default FOV by Roblox is 70 so I'd recommend choosing a value below it  

`CameraController:Shake(intensity: number,  interval: number, duration: number)` Shake the camera, intensity describes how far the camera offsets, interval how often it offsets and duration for how long the shake is going

`CameraController:Zoom(FOV: number, timeToTween: number, duration: number)`  Pretty self explanatory, FOV is the FOV it is going to zoom to, timeToTween the tame it takes for the tween and duration how long the zoom stays active, if duration is nil it stays until FOV is set otherwise


## Example Usage
```lua
local rbxImmersion = require(game:GetService("ReplicatedStorage").rbxImmersion.rbxImmersion) -- Load the rbxImmersion Module Loader

local CameraModule = rbxImmersion.Camera -- Load the camera component
local Camera = CameraModule.Get() -- Initializes the code

task.wait(3)
Camera:Shake(1.8, 0.03, 0.3) -- Shake the camera with the intensity of 1.8 and a shake interval of 0.03 for 0.3 seconds
task.wait(1)
Camera:Breath(50, 5) -- Breathing effect with FOV 50 for 5 seconds
task.wait(6)
Camera:Zoom(10, 1, 5) -- Zoom in to a FOV of 10, time until tween is finished is 1 and time until the zoom is reset is 5
```