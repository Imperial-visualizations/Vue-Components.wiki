# Basic Toggle

The `iv-toggle-basic` is a button that allows users to switch between two modes. <br/>
It is possible to disable the toggle.

## Usage

![Toggle Basic](./assets/ToggleBasicTrueMode.png)
![Toggle Basic](./assets/ToggleBasicFalseMode.png)
![Toggle Basic](./assets/ToggleBasicDisabled.png)

## API

Note: This component is in ToggleBasic.vue

### Props
Name:           initialMode <br/>
Type:           Boolean <br/>
Default:        true <br/>
Description:    Setting the initial toggle boolean <br/>

Name:           toggleDisabled <br/>
Type:           Boolean <br/>
Default:        false <br/>
Description:    Disable the input <br/>

### Events
Name:           toggleswitched <br/>
Description:    Emitted when the toggle is clicked <br/>
Value:          toggleMode <br/>