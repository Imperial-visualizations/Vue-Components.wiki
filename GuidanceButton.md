# Guidance Button

Help button.

# Usage

![Image of Guidance Button](./assets/guidanceButton.PNG)

This is an interactive element that the developer should use to display associated with the components it is contianed within or near too. Works in conjunction with the guiadanceSystem.

## API Reference
### Props

- `guidanceIdentifier`- String, used to link a specific guidanceButton to a specific object within the guidance_branch_list/branch_data
- `buttonStyle`, Boolean, default = true, removes styling if false
### Events

- `guidance-button-click` - emmited on button click along with guidanceIdentifier, guidanceSystem then handels what modal to show associated with guidanceIdentifier

## Examples
```vue
<template>
<iv-toggle-hotspot id="iv-toggle-hotspot-topleft" position="topleft" title="TOP LEFT">
            <iv-guidance-button guidanceIdentifier="A4"/>
</iv-toggle-hotspot>
</template>

```

