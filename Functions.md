![yes](https://github.com/user-attachments/assets/c60b714e-1d27-4045-a60a-0636b2091564)

***
# addGridBG
## addGridBG(tag:String, cellWidth:Int, cellHeight:Int, width:Int, height:Int:, xVel:Int, yVel:Int)
Creates a Grid BG with a specific Width, Height And Speed and store it as the name input in "tag".
* `tag - Grid's name tag to save`
* `cellWidth - Width of a grid cell`
* `cellHeight - Height of a grid cell`
* `width - Grid's width size`
* `height - Grid's height size`
* `xVel - Grid's speed on the X-axis`
* `yVel - Grid's speed on the Y-axis`

## Example :
* ## `addGridBG("resultbggrid", 80, 80, 160, 160, 20, 20)`

## Showcase :
![grid](https://github.com/user-attachments/assets/131183cd-641c-4818-bf66-7560b69e7859)

***
# addBackdrop
## addBackdrop(tag:String, image:String, xVel:Int, yVel:Int)
Creates a Backdrop with a Image and store it as the name input in "tag".
* `tag - Backdrops's name tag to save`
* `image - Backdrop's Image Path images/`
* `xVel - Backdrops's speed on the X-axis`
* `yVel - Backdrop's speed on the Y-axis`

## Example :
* ## `addBackdrop("mytag", 'menuBG', 100, 100)`

## Showcase : 
![backdrop](https://github.com/user-attachments/assets/4b987303-1616-4268-9984-e889df1ba2e7)

***
# removeBackdrop
## removeBackdrop(tag:String)
Removes the existing backdrop with the name specified in "tag."
* `tag - The name tag of the backdrop to remove`