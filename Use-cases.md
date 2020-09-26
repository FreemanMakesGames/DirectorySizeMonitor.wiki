## Analyzing what a Windows update changed
Before a Windows update, I scanned the C drive with a depth of 5, and saved the result. After Windows reboots and finishes the update, I scanned the C drive again, and loaded and compared with the previous result.

![Image of windows update use case](https://raw.githubusercontent.com/FreemanMakesGames/DirectorySizeMonitor/master/docs/use_cases/windows_update.jpg)

At the granularity with a depth of 2, it was shown that `C:/Windows/assembly` was changed a lot during the update.

