Welcome to the mmignoreall wiki!

A little more complete than many others circulating and contains a help to explain the options.

# Use
**Syntax:** mmginoreall < note the 'all'>. The entirety of the code can be found inside this alias.

Understand that setting defs or misc means m&m will ignore those 'even' if you select them in defup/keepup.

Also for those of you who have patched riding to work, turn it back on if you do all, on, or misc.

# Download.
[download mmignoreall here](https://github.com/steingrim/mmignoreall/raw/main/build/mmignoreall.mpackage)

# Installation.

You will find that mmignoreall is downloaded as an mpackage called "mmignoreall.mpackage" and is probably in your 'Downloads' folder.

The mmignoreall.mpackage is meant to be installed though the mudlet 

I like to empty out my downloads so I move these files into my profiles, but you may be able to install directly from your 'Downloads' folder.


## Package loading order.

Checking mmignoreall loading order or alias placement.

#


The mmignoreall package alters the dozens of the configuration settings of m-mf/m&mf. Because of this, it must 'load' after m-mf/m&mf does.

You can do this two ways:
1. The order of folders within the **mudlet code editor**.
1. or how the package is installed.

#### Via folder placement.
Have the mmignore folder is after any m-mf/m&mf folders. 
[Note: You don't have to do anything if the folder is already below the m-mf/m&mf folders]

You can make sure that the mmignore folder is below the mm ones like:

![shows gif of how to drag the mmignore folder to change its placement.](https://i.gyazo.com/68bb33c95af522b99bcedd7b481858ab.gif)

#### or Via Install

Code loads generally in the order it is installed so you can do any of the following:

1. Install mmignoreall package after m-mf/m&mf is installed.
1. Remove mmignoreall package and re-install mmignore package after m-mf/m&mf is installed.
