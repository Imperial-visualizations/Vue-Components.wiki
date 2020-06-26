# Dropdown List

The `iv-dropdown-list` is a button allows users to select a mode from a display/hide list of modes
It is possible to disable the dropdown.

## Usage

![Dropdown List](./assets/DropdownListMode1.png)
![Dropdown List](./assets/DropdownListDropdownMode.png)
![Dropdown List](./assets/DropdownListSelectMode.png)
![Dropdown List](./assets/DropdownListMode2.png)

## API

Note: This component is in DropdownList.vue and builds on DropdownListElement.vue

### Props
Name:           initialDropdownIndex <br/>
Type:           Number <br/>
Default:        0 <br/>
Description:    Setting the initial dropdown mode <br/>

Name:           dropdownItems <br/>
Type:           Array <br/>
Required:       true <br/>
Default:        ["Option 1", "Option 2", "Option 3"] <br/>
Description:    The array container for the dropdown list text <br/>

Name:           showList <br/>
Type:           Boolean <br/>
Default:        false <br/>
Description:    Boolean controlling the hide/display of dropdown <br/>

Name:           dropdownDisabled <br/>
Type:           Boolean <br/>
Default:        false <br/>
Description:    Disable the dropdown button <br/>

### Events
Name:           dropdownlistbuttonclicked <br/>
Description:    Emitted when the dropdown button is clicked <br/>
Value:          dropdownIndex <br/>

Name:           dropdownlistelementclicked <br/>
Description:    Emitted when the list element is clicked <br/>
Value:          click event <br/>
