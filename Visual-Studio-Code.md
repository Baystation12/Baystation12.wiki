### Preamble

This article assumes you already have familiarity with VSCode and is geared towards that. If you need more of a tour, 

### Extensions
There are several Visual Studio Code extensions designed to make working with the DM language easier and faster.

To use them, you'll need **Visual Studio Code,** a free editor. You can download VSC here: https://code.visualstudio.com/

The first extension you'll want is **DM Language Support**, which adds syntax highlighting for .dm, .dmm and .dme files. You can install this extension here: https://marketplace.visualstudio.com/items?itemName=gbasood.byond-dm-language-support

The final extension you need is the **DM Language Server**. The language server allows you to do things like this:

![](https://i.imgur.com/JaOnCMF.png)
![](https://i.imgur.com/JB4QhsU.gif)

It also has auto-complete, proc helpers as you type, and many other useful features. You can find this extension (and documentation on its features) at https://marketplace.visualstudio.com/items?itemName=platymuus.dm-langclient

### Other extensions

[Open](https://marketplace.visualstudio.com/items?itemName=sandcastle.vscode-open) allows you to open any file in VSC in your default program for running that file. This is useful to open up icon files for the visual editors, as VSC will not open them properly. 

[Bookmarks](https://marketplace.visualstudio.com/items?itemName=alefragnani.Bookmarks) helps mark your place in the code, useful if you do a lot of jumping around between files.

[gitlens](https://marketplace.visualstudio.com/items?itemName=eamodio.gitlens) displays the little in line unobtrusive git blames, and a few other informational git related things to help you look up the history of the code.

### Build tasks
By default, the DM Language Client above includes a 'Build BYOND' task to compile within VSC. You'll need to add this task snippet to your tasks.json file, and editing the path to your dreamdaemon.exe file.

```
        {
            "label": "Run Test Server",
            "group": "test",
            "command": "C:/PATH/TO/BYOND/bin/dreamdaemon.exe",
            "args": ["${workspaceRoot}/baystation12.dmb", "-invisible", "-verbose"]
        }
```

-verbose is optional, but it forces dreamdaemon to continue outputting full runtime error information. Without it, it can actually cut off some of the runtime info, very important in testing!

-invisible keeps it from being listed on the hub.

-once is an optional switch you can use which stops the server automatically once you log out (but it leaves dreamdaemon running)

### Optional extra setup
#optional-extra-setup

This wiki entry is meant to be brief, there's lots more that you can configure to make your life easier over on the [Setting up VSCode for developing with baystation](https://forums.baystation12.net/threads/setting-up-vscode-for-developing-with-baystation.7635/#post-102372) thread if you wish, look at the second post.