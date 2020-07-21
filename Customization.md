## Sections
- [Overview](#overview)
- [General Settings](#general-settings)
- [Color Settings](#color-settings)

&nbsp;

## Overview

You can customize the following features of xprint:
- The text used for each "tab" of indentation.
- Whether or not to show index numbers in an Array.
- Whether or not to show the entire path for the file a Proc was
  defined in, or just an abbreviated version.
- Whether or not to show braces used for Arrays, Hashes, and Objects.
- The formats to show Dates, Times, and DateTimes in.
- Whether or not to use color in the output.
- What colors each kind of item in the output should use.
- What terminal color codes each color should use.
    - Changing these codes are more for if you know how to use terminal
      color codes, and your terminal supports 88 or 256 colors and you
      want richer color customization.

&nbsp;

## General Settings
To customize xprint, you just need to call the `XPrint.set` method in the
XPrint module, and give it any of the following keyword arguments:

```rb
XPrint.set(
    tab:             "\t",
    indexes:         true,
    full_proc_path:  false,
    braces:          true,
    date_format:     '%F',
    time_format:     '%c',
    datetime_format: '%FT%T%:z',
    color:           false
)
```
*The default values are also shown above.*

&nbsp;

## Color Settings
Out of the box, xprint supports all the basic supported terminal colors.

For reference on these colors, I recommend
[this link](https://misc.flogisoft.com/bash/tip_colors_and_formatting).

To customize which kind of items in the output have which color, you
can use the `XPrint.set_color_for` method:

```rb
XPrint.set_color_for(
    attribute:   :blue,
    bigdecimal:  :darkcyan,
    classname:   :darkgreen,
    classobject: :green,
    date:        :red,
    datetime:    :purple,
    false:       :darkred,
    float:       :cyan,
    index:       :darkgrey,
    integer:     :cyan,
    module:      :green,
    nil:         :darkpurple,
    proc:        :darkyellow,
    rational:    :darkcyan,
    string:      :yellow,
    struct:      :green,
    symbol:      :darkblue,
    time:        :darkblue,
    true:        :darkgreen 
)
```
*The default values are also shown above.*

If you want to customize the color codes for each color, you can
use the `XPrint.set_color_code_for` method:

```rb
XPrint.set_color_code_for(
    black:      "\e[30m",
    blue:       "\e[94m",
    darkblue:   "\e[34m",
    cyan:       "\e[96m",
    darkcyan:   "\e[36m",
    green:      "\e[92m",
    darkgreen:  "\e[32m",
    grey:       "\e[37m",
    darkgrey:   "\e[90m",
    red:        "\e[91m",
    darkred:    "\e[31m",
    purple:     "\e[95m",
    darkpurple: "\e[35m",
    yellow:     "\e[93m",
    darkyellow: "\e[33m",
    reset:      "\e[0m"
)
```
*The default values are also shown above.*