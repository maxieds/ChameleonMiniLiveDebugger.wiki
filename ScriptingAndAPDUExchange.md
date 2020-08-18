# Scripting and APDU command exchange in the application

## Direct (raw) APDU command exchange

There are a couple of ``SEND`` and ``SEND_RAW`` commands to transfer APDU-style sequences of bytes to the device documented in the [chameleon commands](https://rawgit.com/emsec/ChameleonMini/master/Doc/Doxygen/html/_page__command_line.html). Additionally, a long time ago (in a galaxy, not so far away ...) I started wondering how to spawn an ad-hoc NFC device connections much like the [standard Android NFC connection API](https://developer.android.com/reference/android/nfc/package-summary) would give users. The result is seen in the following application sub-tab:

<img src="https://user-images.githubusercontent.com/22165688/90468279-384da780-e0e4-11ea-9e93-fa0a93f7b968.png" width="300" />

This sub-tab enables users to grok, or otherwise lookup in realtime, particular APDU command combinations from a detailed, multi-device-spec dictionary compiled [from within the app source](https://github.com/maxieds/ChameleonMiniLiveDebugger/tree/master/app/src/main/res/raw).

## Scripting

*This feature is a work in progress (under construction).* In principle, the idea is to run a short shell-like script with a list of in-order [commands](https://rawgit.com/emsec/ChameleonMini/master/Doc/Doxygen/html/_page__command_line.html) recognized by the Chameleon device terminal, or otherwise encode notation for directly transferring a sequence of bitwise APDU commands to the device. 