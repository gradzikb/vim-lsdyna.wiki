The plugin gives you commands to operate *DEFINE_CURVE data lines:
- LsDynaScale
- LsDynaShift
- LsDynaResample
- LsDynaAddPoint

Detail description of each command you can find in plugin documentation: `:help lsdyna-commands`

###LsDynaScale

VIM help `:help lsdyna-scale`

Description: Scale x and/or y value on the curve.

Syntax `:LsDynaScale x_sf y_sf`

Arguments:
x_sf - scaling factor for x data (default value 1.0)
y_sf - scaling factor for y data (default value 1.0)

Example of use:

![vimLsDynaScale](https://raw.github.com/wiki/gradzikb/vim-lsdyna/screenshots/vimLsDynaScale.gif)

###LsDynaShift