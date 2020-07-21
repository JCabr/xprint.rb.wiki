XPrint has a few functions you can use, which are detailed below.

### Function namespaces:
- [XPrint](#xprint)
- [Global](#global)

&nbsp;

## XPrint
### **xp(\*args)**
Expands the data given in the \*args, and prints it out.

### **xpand(x, indent: '', tab: "\t")**
Takes the data given in `x` and expands it for pretty printing.

The `indent` sets the starting indentation, and `tab` sets the
spacing to add for each extra indent.

### **load(config)**
Loads a YAML config file relative to the file this method is called in.

### **load_file(config)**
Loads a YAML config file from the file given to this method.

### **set(\*\*kwargs)**
Takes in keyword arguments describing what features of XPrint you want to
set.

A list of the possible keyword arguments is 
[here](https://github.com/JCabr/xprint.rb/wiki/Customization#general-settings).

### **set_color_for(\*\*kwargs)**
Takes in keyword arguments describing what colors you want XPrint to use
for certain items in the output, if colored text is enabled.

A list of the possible keyword arguments is 
[here](https://github.com/JCabr/xprint.rb/wiki/Customization#color-settings).

### **set_color_code_for(\*\*kwargs)**
Takes in keyword arguments describing what color codes you want XPrint
to use for the colors XPrint supports.

A list of the possible keyword arguments is 
[here](https://github.com/JCabr/xprint.rb/wiki/Customization#color-settings).

&nbsp;

## Global

### **xp(\*args)**
Same as **[Xprint.xp](#xprint)**

### **xpand(x, indent: '', tab: "\t")**
Same as **[Xprint.xpand](#xprint)**