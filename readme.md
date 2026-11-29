This input manager is meant to automatically handle the inputs of keyboards, controllers, and touch based joysticks and buttons. 

## HOW TO USE
### Mapping your controls
First, you create an array that contains the list of inputs in your game. It is HEAVILY recommended to have the inputs ``Up``, ``Down``, ``Left``, and ``Right``. Without those specific inputs, many of the events tied to directional inputs will not work.

Then, you create a mapping structure. The objects inside of the structure should all be strings and should be named identically to the inputs that you created in the above array.

Here's the default input list:
| **Input list** |
|----------------|
| up             |
| down           |
| left           |
| right          |
| a              |
| b              |
| x              |
| y              |
| back           |
| start          |
| lb             |
| rb             |
| lt             |
| rt             |
| ls             |
| rs             |

---
By default, gamepads are mapped to the above

For mapping keyboards, you simply name them the key you would input. For example, for the ``z`` key, you would simply type the letter as is, and for something like the enter/return key, you type ``Return``. The keyboard mapping also includes mouse mapping, with the format ``Mouse[The name of your mouse button]``. Touch inputs only function as the left mouse button within the extension. There is an expression that gives you the last mouse input you entered in said format, included in the extension. Useful for allowing player remapping. When using the extension, touchscreen mouse inputs have to be disabled and enabled through the extension's events, as otherwise, the extension would re-enable them, due to repeatedly disabling and re-enabling them to isolate touch input to only be recognized as the left mouse input. 

Default mapping for keyboard:
| **Input list** | **Keyboard mapping** |
|----------------|----------------------|
| up             | ``Up``                   |
| down           | ``Down``                 |
| left           | ``Left``                 |
| right          | ``Right``                |
| a              | ``z``                    |
| b              | ``x``                    |
| x              | ``a``                    |
| y              | ``s``                    |
| back           | ``Escape``               |
| start          | ``Return``               |
| lb             | ``d``                    |
| rb             | ``c``                    |
| lt             | ``f``                    |
| rt             | ``v``                    |
| ls             | ``g``                    |
| rs             | ``b``                    |

For mapping controllers, you instead use the names of the inputs according to the gamepad extension.
Here's the list, to make things easier:
| **Input**         | **Text**            |
|-------------------|---------------------|
| A button/X        | ``A``                   |
| B button/O        | ``B``                   |
| X button/Square   | ``X``                   |
| Y button/Triangle | ``Y``                   |
| LB/L1             | ``LB``                  |
| RB/R1             | ``RB``                  |
| LT/L2             | ``LT``                  |
| RT/R2             | ``RT``                  |
| Dpad Up           | ``Up``                  |
| Dpad down         | ``Down``                |
| Dpad left         | ``Left``                |
| Dpad right        | ``Right``               |
| Select/back/share | ``Back``                |
| start/options     | ``Start``               |
| LS press          | ``Click\_Stick\_Left``  |
| RS press          | ``Click\_Stick\_Right`` |

You do not need to map multitouch buttons in the same way as above. Simply rename them to the input on the input list.

For both keyboard and gamepad inputs, blank mappings are automatically removed from the list.

### Using your controls
Assuming that your controls are adequately mapped, you can use them in many ways.

You have the option to use the primary/left analog input as a dpad, You can get directional input angles (including on speficic axes), and you can get precise analog input from both multitouch controls and gamepad, simultaneously.

---
Made with love, By Fuzzy.