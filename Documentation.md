# Getting Started
The main basics in the top of your script should be this
```lua
local GuiLibrary = loadstring(game:HttpGet("https://raw.githubusercontent.com/Alteral323/v/main/libs/ui.lua"))()()
```

You can also make a custom save folder within `vape/Profiles` with a custom save file called `arsenal`
```lua
local GuiLibrary = loadstring(game:HttpGet("https://raw.githubusercontent.com/Alteral323/v/main/libs/ui.lua"))()("joe hub", "arsenal")
```

This will get the library that vape is made from when you execute vape.

All objects are stored in a table called `ObjectsThatCanBeSaved` to make saving and loading easier

This table will have everything, tabs, buttons, toggles, etc

```lua
GuiLibrary.ObjectsThatCanBeSaved
```

From this point we will move on to creating modules

# Creating Modules
In the script we have tabs like Combat, Blatant, etc. Getting tabs is done by going through ObjectsThatCanBeSaved

```lua
local Combat = GuiLibrary.ObjectsThatCanBeSaved.CombatWindow.Api
local Blatant = GuiLibrary.ObjectsThatCanBeSaved.BlatantWindow.Api
local Render = GuiLibrary.ObjectsThatCanBeSaved.RenderWindow.Api
local Utility = GuiLibrary.ObjectsThatCanBeSaved.UtilityWindow.Api
local World = GuiLibrary.ObjectsThatCanBeSaved.WorldWindow.Api
```

Now that we have got the tabs its time to create buttons Creating stuff is done using tables

```lua
local ESP = Render.CreateOptionsButton({
    Name = "ESP", -- name of object
    Function = function(callback) -- function that is called when toggled
        if callback then
            print("enabled")
        else
            print("disabled")
        end
    end,
    HoverText = "Placeholder", -- text that will show up after hovering over the button (optional)
    Default = true, -- enabled on startup (optional)
    ExtraText = function() return " Placeholder" end -- text that goes next to the button in Text GUI (optional)
})
```