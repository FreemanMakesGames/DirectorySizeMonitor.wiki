## Case 1: Investigating a bloated game project

Unreal Engine game projects whose IDE is Visual Studio tend to become unacceptably large after a while. I scanned such a bloated project.

![Image of UE4 use case](https://raw.githubusercontent.com/FreemanMakesGames/DirectorySizeMonitor/master/docs/use_cases/unreal_engine_big_entry_1.jpg)

At a display depth of 1, i.e. the root directory of the project, it's clear that the `.vs` directory is the biggest entry, far larger than others.

![Image of UE4 use case](https://raw.githubusercontent.com/FreemanMakesGames/DirectorySizeMonitor/master/docs/use_cases/unreal_engine_big_entry_2.jpg)

At a display depth of 5, it's shown that a directory named `AutoPCH` is taking up most of the space. This directory is created by Visual Studio, and contains automatic precompiled headers, which are related to Intellisense stuff. This is what's responsible for bloating up the project's size.


## Case 2: Analyzing what a Windows update changed

One may wonder what a Windows update changes in the system. Before a Windows update, I scanned the C drive with a depth of 5, and saved the result. After Windows reboots and finishes the update, I scanned the C drive again, and loaded and compared with the previous result.

![Image of windows update use case](https://raw.githubusercontent.com/FreemanMakesGames/DirectorySizeMonitor/master/docs/use_cases/windows_update.jpg)

At a display depth of 2, it was shown that `C:/Windows/assembly` gained a lot in size during the update. It may very well be the main payload of the Windows update.
