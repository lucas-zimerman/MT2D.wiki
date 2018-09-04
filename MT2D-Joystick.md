With MT2D Joystick, you'll be able to read multiple keys pressed on the keyboard at once and also to read the inputs of a joystick, 

NOTE: This function should not be used at the same time with MT2D Keyboard since it'll interfere with its functionality.

Important information about the way MT2D Works for now:

* The support of Joystick and multiple keys, for now, is only supported using SDL.
* On Windows 8/10 it uses the accelerometer as a joystick, this feature cannot be disabled by a setting.
* On Android/Windows 8/10, the touch event is handled as a space key pressed. (It doesn't handle multi-touch)
* <!>Multiple Keys pressed neither a joystick are yet not supported on Windows/Linux/MS-DOS.
* You can link up to 4 keyboard keys to be mapped as joystick buttons.
* The axis goes from -65535 (totally on left or bottom) up to 65535 (totally on right or top)
* The arrow keys from the keyboard will always trigger the extremes like 65535 and -65535.

### Functions Definition

* MT2D_Joystick_Init: Initialize the Joystick Events and other functions.
* MT2D_Joystick_Close: Stop the Joystick Events and other functions
* MT2D_Joystick_Update: Gather information from the keyboard and store it under a Joystick struct.
* MT2D_Joystick_Touched: Return if some event was stored in the Joystick struct (like a joystick move, acelerometer, keyboard touch)
* MT2D_Joystick_ArrowKey_Touched: Return if the arrow keys were touched
* MT2D_Joystick_LeftArrow_Touched: Return if the horizontal arrow was touched or moved
* MT2D_Joystick_RightArrow_Touched: Return if the vertical arrow was touched or moved
* MT2D_Joystick_Map_Button01: Link a keyboard Key as the Button 1
* MT2D_Joystick_Map_Button02: Link a keyboard Key as the Button 2
* MT2D_Joystick_Map_Button03: Link a keyboard Key as the Button 3
* MT2D_Joystick_Map_Button04: Link a keyboard Key as the Button 4
* MT2D_Joystick_Button_Touched: Return if the button by the given ID was pressed
* MT2D_Joystick_Get_LeftAxisX: get a value from -65535 to 65535
* MT2D_Joystick_Get_LeftAxisY: get a value from -65535 to 65535
* MT2D_Joystick_Get_RightAxisX: get a value from -65535 to 65535
* MT2D_Joystick_Get_RightAxisY: get a value from -65535 to 65535