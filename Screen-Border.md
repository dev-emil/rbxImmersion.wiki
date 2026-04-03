## General Information
### Loading the component
```lua
local BorderModule = require(path.to.rbxImmersion.script).screenBorder
```
### Preview
<img src="https://github.com/user-attachments/assets/0398ea67-cfa0-4f9e-905a-2c37b970168b" style="max-width: 100%; height: auto;" />

### Tree
<img width="133" height="166" alt="image" src="https://github.com/user-attachments/assets/675b46b3-94f1-4f4d-90cc-1fb8d8413c83" />


## Methods
`local Border = BorderModule.Get()` Creates or loads the border  

`Border:Enable()` / `Border:Disable()` Turns the enabled property of the ScreenGui to true/false  

`Border:Fade(time: number, transparency: number)` Tweens the Transparency of the border in x seconds  

`Border:ChangeColor(color: ColorSequence)` Change the Color of the Gradient to a ColorSequence  

`Border:ChangeColorStatic(color: Color3)` Change the Color of the Gradient to a static color  

`Border:Blink(speed)` Shows the border for x seconds and hides it again  

`Border:StartRotation(speed: number)` Rotates the main gradient so the colors "slide" through the border, **speed is in °/s**  

`Border:StopRotation()` Stops the rotation  

`Border:Rotate(angle: number)` Sets the rotation to a specific value  


## Example Usage
```lua
local rbxImmersion = require(game:GetService("ReplicatedStorage").rbxImmersion.rbxImmersion) -- Load the rbxImmersion Module Loader
local BorderModule = rbxImmersion.screenBorder -- Load the screenBorder component
local Border = BorderModule.Get() -- Create or get the screen border
Border:Enable() -- Set the ScreenGui.Enabled to true, however the border will not be visible since the transparency is set to 1
Border:ChangeColor(ColorSequence.new({
	ColorSequenceKeypoint.new(0, Color3.new(0, 0, 1)),
	ColorSequenceKeypoint.new(1, Color3.new(1, 0, 0))
})) -- Change the color to red and blue
Border:Fade(0.3, 0) -- Fades the transparency to 0 in 0.3 seconds which makes the border visible
Border:StartRotation(100) -- Starts rotating with 100 °/s
task.wait(10)
Border:StopRotation() -- Stops the rotation
```