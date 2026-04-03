## General Information
### Loading the component
```lua
local CameraModule = require(path.to.rbxImersion.script).Camera
```


## Methods
`CameraModule.Get()` Initializes the script  

`CameraController:Breath(intensity: number, duration: number)` Breathing effect on the camera by changing the FOV. Intensity describes the FOV the camera is set to, default FOV by Roblox is 70 so I'd recommend choosing a value below it  

`CameraController:Shake(intensity: number,  interval: number, duration: number)`  


## Example Usage
```lua
local rbxImersion = require(game:GetService("ReplicatedStorage").rbxImersion.rbxImersion) -- Load the rbxImersion Module Loader

local CameraModule = rbxImersion.Camera -- Load the camera component
local Camera = CameraModule.Get() -- Initializes the code

task.wait(3)
Camera:Shake(1.8, 0.03, 0.3) -- Shake the camera with the intensity of 1.8 and a shake interval of 0.03 for 0.3 seconds
task.wait(1)
Camera:Breath(50, 5) -- Breathing effect with FOV 50 for 5 seconds
```