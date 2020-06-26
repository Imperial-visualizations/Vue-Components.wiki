# Advance Toggle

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
Name:           initialDropdownIndex
Type:           Number
Default:        0
Description:    Setting the initial dropdown mode

Name:           dropdownItems
Type:           Array
Required:       true
Default:        function () { return ["Option 1", "Option 2", "Option 3"] }
Description:    The array container for the dropdown list text

Name:           dropdownDisabled
Type:           Boolean
Default:        false
Description:    Disable the dropdown button

### Events
Name:           dropdownelementclicked
Description:    Emitted when the dropdown button is clicked
Value:          dropdownIndex