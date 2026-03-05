# Scripting and APDU command exchange in the application

## Direct (raw) APDU command exchange

There are a couple of ``SEND`` and ``SEND_RAW`` commands to transfer APDU-style sequences of bytes to the device documented in the [chameleon commands](https://rawgit.com/emsec/ChameleonMini/master/Doc/Doxygen/html/_page__command_line.html). The usage available in the app is summarized as follows:

<img src="https://user-images.githubusercontent.com/22165688/96054475-b661cc80-0e4f-11eb-852b-2b336819ce7a.png" width="300" />

<img src="https://user-images.githubusercontent.com/22165688/96056686-3cccdd00-0e55-11eb-8b11-592184b6d70e.png" width="300" />

This subtab enables users to grok, or otherwise lookup in realtime, particular APDU command combinations from a detailed, multi-device-spec dictionary compiled [from within the app source](https://github.com/maxieds/ChameleonMiniLiveDebugger/tree/master/app/src/main/res/raw).