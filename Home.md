# mysql-connector-c

This repository contains a copy of the mysqlclient library that is compatible with iOS, along with the associated headers. I put this on github because it can be somewhat complicated to get the binary build. However, I'm not a very active user of the library, and it may be outdated. Before the 6.1.6 release of the library it had been a while, and people we're looking to upgrade, but couldn't get it to build. Below is the process I used to build the library; if you are looking to update, please send PRs of the updated library to this repository!

## Building mysqlclient

Before starting, make sure you have cmake installed. I used homebrew to install my version:

```
brew install cmake
```

We'll want to start off by building an Xcode project. This gives us some familiar territory to work in:

```
cmake -G "Xcode" -DCMAKE_OSX_ARCHITECTURES="x86_64"
```

The use of the x86_64 architecture seems required to get the library to build the right i386 and x86_64 symbols, even though we'll be changing how it's built inside the project.

After cmake finishes, open up the project file that it generated, 'LibMySQL.xcodeproj'. Change the target to 'mysqlclient'; we don't care to build anything but the client library.

Click on the project file. Make sure that the project is selected in the left pane, and not one of the targets. Go to Build Settings, and find the Base SDK setting. Change this to "Latest iOS". 

Next, we need to remove the "comp_err" target from getting built. I end up getting `target specifies product type 'com.apple.product-type.tool', but there's no such product type for the 'iphonesimulator' platform` if we try to build right now. "comp_err" doesn't actually seem used by the client library, so we can safely remove it. To get it removed, go to the "GenError" target, then select the Build Phases tab, and remove "comp_err" from the list of Target Dependencies.

