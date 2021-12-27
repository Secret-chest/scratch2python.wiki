This page documents the class methods. It's important to know if you're going to contribute, because we have built a lot of methods to make your work easier.

## `Block` methods
`getInputValue(self, inputId, lookIn=(1, 1)` - Returns block input value. The location in the input (which is a list) can be specified using the optional lookIn argument.  
`getMenuValue(self, menuId)` - Returns dropdown menu value.  
`getFieldValue(self, fieldId, lookIn=0)` - Returns block field value. The location in the field (which is a list) can be specified using the optional lookIn argument.  
`getBlockInputValue(self, inputId, lookIn=0)` - Returns input value for inputs pointing to a block ID.  

## `TargetSprite` methods
`setXy(self, x, y)` - Sets the X and Y position of the sprite (in Scratch coordinates).  