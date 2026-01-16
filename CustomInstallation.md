# Installation of the application

## Install from the signed latest release APK

See the list of attached, developer signed binaries on the [latest releases page](https://github.com/maxieds/ChameleonMiniLiveDebugger/releases/latest). If you encounter issues, please be sure to promptly post a [new issue](https://github.com/maxieds/ChameleonMiniLiveDebugger/issues).

## Compile and roll your own

A work in progress (see [current active issue](https://github.com/maxieds/ChameleonMiniLiveDebugger/issues/27)). At minimum, clone this repository by running the following command at your terminal of choice:

```bash
git clone https://github.com/maxieds/ChameleonMiniLiveDebugger.git
``` 

Then proceed to compile the binary APK for the application using [Android Studio](https://developer.android.com/studio). It will incur you enabling [Android platform developer options](https://developer.android.com/studio/debug/dev-options) on your phone to install this way. Note that the ``antlr`` (ANTLR-4) command must be installed in the Android Studio (or user) working shell path.