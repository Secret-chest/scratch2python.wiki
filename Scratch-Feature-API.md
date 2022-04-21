This page documents the class methods and some functions. It's important to know if you're going to contribute, because we have built a lot of methods to make your work easier.

## `Block` methods
`getInputValue(self, inputId, lookIn=(1, 1)` - Returns block input value. The location in the input (which is a list) can be specified using the optional `lookIn` argument.  
`getMenuValue(self, menuId)` - Returns dropdown menu value.  
`getFieldValue(self, fieldId, lookIn=0)` - Returns block field value. The location in the field (which is a list) can be specified using the optional `lookIn` argument.  
`getBlockInputValue(self, inputId, lookIn=0)` - Returns input value for inputs pointing to a block ID.  
`getCustomInputValue(self, number, lookIn=(1, 1))` - Returns input value for custom block arguments.
`evaluateBlockValue(self)` - Sort of a `execute(block)` for reporters.

## `TargetSprite` methods
`setXy(self, x, y)` - Sets the X and Y position of the sprite (in Scratch coordinates).
`setXyDelta(self, dx, dy)` - Sets the X and Y position of the sprite relative to the current one (in Scratch coordinates).
`setCostume(self, costumeId)` - Changes the costume and renders it.

## `scratch.py` functions
`loadSvg(svgBytes)` - Loads a SVG string.
`refreshScreenResolution()` - Redraws the screen.
`getStage() -> stage TargetSprite` - Returns the stage.
`execute(block, s, keys=[])` - Run the given block object. `s` is the parent sprite and `keys` is the list of pressed keys. You probably won't need to call this as it's handled by `main.py`.
