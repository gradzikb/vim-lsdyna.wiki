The plugin gives you commands to operate *DEFINE_CURVE data lines:
- LsDynaScale
- LsDynaShift
- LsDynaResample
- LsDynaAddPoint

Detail description of each command you can find in plugin documentation: `:help lsdyna-commands`
***
###LsDynaScale

Description: Scale x and/or y value on the curve.

Syntax `:LsDynaScale x_sf y_sf`

Documentation `:help lsdyna-scale`

Example of use:

![vimLsDynaScale](https://raw.github.com/wiki/gradzikb/vim-lsdyna/screenshots/vimLsDynaScale.gif)
***
###LsDynaShift

Description: Shift x and/or y value on the curve.

Syntax `:LsDynaScale x_shift y_shift`

Documentation `:help lsdyna-shift`

Example of use:

![vimLsDynaShift](https://raw.github.com/wiki/gradzikb/vim-lsdyna/screenshots/vimLsDynaShift.gif)
***
###LsDynaResample

Description: Resample curve with new number of points.

Syntax `:LsDynaScale -p number_of_points` `:LsDynaScale -i increment`

Documentation `:help lsdyna-resample`

![vimLsDynaResample](https://raw.github.com/wiki/gradzikb/vim-lsdyna/screenshots/vimLsDynaResample.gif)
***
###LsDynaAddPoint

Description: Insert a new point.

Syntax `:LsDynaAddPoint new_x`

Documentation `:help lsdyna-addPoint`

![vimLsDynaAddPoint](https://raw.github.com/wiki/gradzikb/vim-lsdyna/screenshots/vimLsDynaAddPoint.gif)