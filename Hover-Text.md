# Hover Text

The `iv-hover-text` is a container that displays an additional container upon mouseover. <br/>
The second container follows the cursor when the cursor is moving within the first container. (See below) <br/>
Both containers are slots for versatility. 

## Usage

![Hover Text](./assets/HoverText1.png)
![Hover Text](./assets/HoverText2.png)

## API

### Props
Name:           hoverElement <br/>
Type:           String <br/>
Default:        "Hover over me" <br/>
Description:    A demonstration of the slot container for main display <br/>

Name:           defaultText <br/>
Type:           String <br/>
Default:        "This is a secret message." <br/>
Description:    A demonstration of the slot container for pop-up display <br/>

### Events
Name:           displayOrHide <br/>
Description:    Emitted when the cursor on the main container <br/>
Value:          mouseover event <br/>

Name:           hoverreposition <br/>
Description:    Emitted when the cursor is moving on the main container <br/>
Value:          mousemove event <br/>
