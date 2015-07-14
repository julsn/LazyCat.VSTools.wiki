Welcome to the LazyCat.VSTools wiki!

This tool will help you to "Attach to Process" in VS in quick and easy way.

#### Support: VS 2010, 2012 and 2013

## Installation:

Put content of [runtime folder](https://github.com/julsn/LazyCat.VSTools/tree/master/runtime) to your local folder and add it as VS add-in folder (use VS -> Tools -> Options -> Environment -> Add-in Security -> Add... or put it to some other VS add-in folders).

Do not forget to unblock all add-in files, because windows block all files that downloaded from internet (use Properties -> Unblock for every file). If add-in files are blocked VS cannot load it and show error

## Configuration

In the AttachTo folder you will find settings.xml
In this file can configure processes which you want attach to (see examples in settings.xml)

For every process Menu item will be created (in the Tools menu).

Also for every process VS Command will be registered so you can assign Keyboard shortcut for specific process.

Command name format LazyCat.VSTools.AttachTo.[_process name_]

Tip: To easy find command in keyboard options type LazyCat :)

Stay tune for new updates :)