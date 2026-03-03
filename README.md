# Krunker Input System

A KrunkScript-based input system for Krunker.io that provides an in-game text input interface.

![Texto Alternativo](media/input.png)

## Overview

This project implements a custom text input system that can be used within Krunker.io maps. It creates an overlay input box that players can type into, with support for various keyboard inputs and customizable appearance.

## Features

- **Custom Input Box**: Renders a styled text input overlay on the game screen
- **Keyboard Support**: Handles alphanumeric characters, common symbols, and special keys
- **Visual Styling**: Customizable width, height, position, and appearance
- **Enter Key Handling**: Processes input when Enter is pressed
- **Character Validation**: Only allows predefined valid characters
- **Shift Key Support**: Handles uppercase/lowercase text input
- **Backspace Support**: Allows text deletion

## Usage

### Opening the Input Box

Press the `0` key to open the input interface.

### Input Controls

- **Type**: Use any alphanumeric key or supported symbols
- **Shift**: Hold Shift for uppercase letters
- **Backspace**: Delete the last character
- **Enter**: Submit the input and close the box

### Supported Characters

The input system supports:
- Letters: `a-z` (with Shift for uppercase)
- Numbers: `0-9`
- Symbols: `space`, `.`, `,`, `?`, `!`, `@`, `#`, `$`, `%`, `^`, `&`, `*`, `(`, `)`, `-`, `_`, `+`

## Configuration

The input box can be customized by modifying the `input` object properties:

```krnk
obj input = {
    width: 250,        // Input box width in pixels
    height: 40,        // Input box height in pixels
    padding: 10,       // Internal padding
    x: 50,             // Horizontal position (% from left)
    y: 20,             // Vertical position (% from top)
    enterKey: 'enter', // Key to submit input
    maxLength: 0,      // Maximum character limit (0 = unlimited)
    content: '',       // Current input content
    shift: false,      // Shift key state
    enabled: false,    // Whether input is active
};
```

## Installation
1. Call the renderInput in the render function
```krnk
public action render(num delta) {
    ...
    renderInput();
    ...
}
```
2. Add the onKeyPressInput and onKeyUpInput to the respective event handlers
```krnk
public action onKeyPress(str key) {
    ...
    onKeyPressInput(key);
    ...
}

public action onKeyUp(str key) {
    ...
    onKeyUpInput(key);
    ...
}
```
3. Call the openInput function to activate the input box (e.g., on a specific key press). The function onInputEnter will be called when the input.enterKey is pressed, allowing you to handle the submitted text.

## Implementation Details

### Key Functions

- `openInput()`: Activates the input system
- `renderInput()`: Renders the input box UI
- `onInputEnter(str text)`: Handles submitted text (currently logs to console)
- `onKeyPressInput(str key)`: Processes keyboard input
- `strInArray(str[] arr, str item)`: Utility function for character validation

### Event Handling

The system hooks into Krunker's event system:
- `onKeyPress()`: Captures keyboard input
- `onKeyUp()`: Handles key release events
- `render()`: Updates the visual interface each frame

## Customization

To customize the input behavior:

1. **Change Activation Key**: Modify the key check in `onKeyPress()`
2. **Custom Text Processing**: Update the `onInputEnter()` function
3. **Visual Styling**: Adjust the CSS properties in `renderInput()`
4. **Character Set**: Modify the `INPUT_VALID_KEYS` array

## Files

- `client.krnk`: Main KrunkScript file containing the input system implementation

## Requirements

- Krunker.io game environment
- KrunkScript support

## License

KrunkScript Copyright (C) FRVR Limited