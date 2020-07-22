## Sections
- [Overview](#overview)
- [General Settings](#general-settings)
- [Color Settings](#color-settings)
- [Using A Config File](#using-a-config-file)

&nbsp;

## Overview

You can customize the following features of xprint:
- The text used for each "tab" of indentation.
- Whether or not to show index numbers in an Array.
- Whether or not to show the entire path for the file a Proc was
  defined in, or just an abbreviated version.
- Whether or not to show braces used for Arrays, Hashes, and Objects.
- The formats to show Dates, Times, and DateTimes in.
- The symbol to use between the key and value in a Hash.
- Whether or not to show commas between items in an Array or Hash.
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
    hash_separator:  ' => ',
    commas:          true,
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
    attribute:      :blue,
    bigdecimal:     :darkcyan,
    classname:      :darkgreen,
    classobject:    :green,
    comma:          :default,
    curly_brace:    :default,
    date:           :red,
    datetime:       :purple,
    equals:         :default,
    false:          :darkred,
    float:          :cyan,
    hash_separator: :default,
    index:          :darkgrey,
    integer:        :cyan,
    module:         :green,
    nil:            :darkpurple,
    parentheses:    :default,
    proc:           :darkyellow,
    rational:       :darkcyan,
    string:         :yellow,
    struct:         :green,
    square_brace:   :default,
    symbol:         :darkblue,
    time:           :darkblue,
    true:           :darkgreen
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

&nbsp;

## Using A Config File
You can also change the functionality of xprint by using a config file
so that you can customize as much as you want while keeping it out
of your code.

An xprint configuration file uses the YAML format, and you can load
your settings by using the `XPrint.load` method.

As an example, let's say we have a file **`xprint.yaml`** in the same
folder as our code file:
```yaml
general:
    color:   on
    braces:  off
    commas:  off
    indent:  '  '
    indexes: off

colors:
    struct: blue
    module: red

color codes:
    # This code makes any yellow text also bold.
    yellow: "\e[1;93m"
```
*Note: The names you use for settings, colors, and color codes are
       the same as when you type them in Ruby.*

We can then load our settings with just:
```rb
XPrint.load 'xprint.yaml'
```

Note that `Xprint.load` will load the file based on a file path relative
to the file you call it in.

 (*You can even use `.` to reference the
current folder or `..` for the parent folder*).

If you want to load your settings using the full path to the file, you
can use `Xprint.load_file`.