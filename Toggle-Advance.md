# Advance Toggle

The `iv-toggle-advance` is a button that allows users to switch between multiple modes. <br/>
It is possible to disable the toggle.

## Usage

![Toggle Advance](./assets/ToggleAdvanceMode1.png)
![Toggle Advance](./assets/ToggleAdvanceMode3.png)
![Toggle Advance](./assets/ToggleAdvanceDisabled.png)

## API

Note: This component is in ToggleAdvance.vue and builds on ToggleAdvanceButton.vue

### Props
Name:           modes <br/>
Type:           Array <br/>
Required:       true <br/>
Default:        ["Option 1", "Option 2", "Option 3"] <br/>
Description:    The array container for the toggle modes text <br/>

Name:           initialModeIndex <br/>
Type:           Number <br/>
Default:        0 <br/>
Description:    Setting the initial toggle mode <br/>

Name:           toggleDisabled <br/>
Type:           Boolean <br/>
Default:        false <br/>
Description:    Disable the input <br/>

### Events
Name:           toggleswitched <br/>
Description:    Emitted when the toggle is clicked <br/>
Value:          toggleMode <br/>