Welcome to the LazyCat.VSTools wiki!

This tool will help you "Attach to Process" in VS in quick and easy way

## Installation:

Put content of [runtime folder](https://github.com/julsn/LazyCat.VSTools/tree/master/runtime) to some folder and add this folder to VS add-in folders
Use VS -> Tools -> Options -> Environment -> Add-in Security -> Add...

Or put it to some other VS add-in folders

## Configuration

In the AttachTo folder you will find settings.xml
In this file can configure processes that you want to attach to (see examples in settings.xml)
For every process Menu item will be created (in the Tools menu)

Also for every process VS Command will be registered so you can assign Keyboard shortcut for specific process 

Command name format LazyCat.VSTools.AttachTo.[_process name_]

Tip: To easy find command in keyboard options type LazyCat :)

Stay tune for new updates :)