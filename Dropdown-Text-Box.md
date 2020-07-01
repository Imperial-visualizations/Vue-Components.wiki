# Dropdown Text Box

The `iv-dropdown-text-box` is a button allows users to display/hide a text box. <br/>
It is possible to disable the dropdown.

## Usage

![Dropdown Textbox](./assets/DropdownTextBoxInitial.png)
![Dropdown Textbox](./assets/DropdownTextBoxShortText.png)
![Dropdown Textbox](./assets/DropdownTextBoxLongText.png)

## API

### Props

Name:           buttonText <br/>
Type:           String <br/>
Default:        "Click me" <br/>
Description:    The string for the button content <br/>
Name:           dropdownText <br/>
Type:           String <br/>
Default:        "Add text" <br/>
Description:    The string for the text box content <br/>
Name:           dropdownDisabled <br/>
Type:           Boolean <br/>
Default:        false <br/>
Description:    Disable the dropdown button <br/>

### Events
Name:           dropdownclicked <br/>
Description:    Emitted when the dropdown button is clicked <br/>
Value:          click event <br/>