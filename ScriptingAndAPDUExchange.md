# Scripting and APDU command exchange in the application

## Direct (raw) APDU command exchange

There are a couple of ``SEND`` and ``SEND_RAW`` commands to transfer APDU-style sequences of bytes to the device documented in the [chameleon commands](https://rawgit.com/emsec/ChameleonMini/master/Doc/Doxygen/html/_page__command_line.html). The usage available in the app is summarized as follows:

<img src="https://user-images.githubusercontent.com/22165688/96054475-b661cc80-0e4f-11eb-852b-2b336819ce7a.png" width="300" />

<img src="https://user-images.githubusercontent.com/22165688/96056686-3cccdd00-0e55-11eb-8b11-592184b6d70e.png" width="300" />

This subtab enables users to grok, or otherwise lookup in realtime, particular APDU command combinations from a detailed, multi-device-spec dictionary compiled [from within the app source](https://github.com/maxieds/ChameleonMiniLiveDebugger/tree/master/app/src/main/res/raw).

## Scripting

*This feature is a work in progress (under construction).* In principle, the idea is to run a short shell-like script with a list of in-order [commands](https://rawgit.com/emsec/ChameleonMini/master/Doc/Doxygen/html/_page__command_line.html) recognized by the Chameleon device terminal, or otherwise encode notation for directly transferring a sequence of bitwise APDU commands to the device. A complete spec of what should eventually work to script operations on/with a live Chameleon device is given in the points [in this overview](https://github.com/maxieds/ChameleonMiniLiveDebugger/projects/3). The script parser / lever will be done with ANTLR4 (in Java) as an imported Android library. This is a very powerful and robust way to provide support for otherwise complicated grammars.

A sketch to the application intended functionality is seen below:

<img src="https://user-images.githubusercontent.com/22165688/96054479-b6fa6300-0e4f-11eb-83d7-b7dc15e3c107.png" width="300" />

### Update (early Spring of 2026):

I am back working actively on the CMLD project and on the work-in-progress scripting functionality. 
Demonstrations of the syntax that is supported by the built-in script parsers are found in 
[this sample directory](https://github.com/maxieds/ChameleonMiniLiveDebugger/tree/master/app/src/main/SampleScripts). 
For example, the following script shows supported functionality:
```bash
$cmdOutput = $$("CONFIG=MF_DESFIRE")
Printf("CMD-RESP(%03d) [%s] ... \n", $cmdOutput->respCode, $cmdOutput->respText)

$cmdOutput = $$("CONFIG?")
Printf("CmdName=%s (%d) [%s] -> %s %s / %s\n", 
       $cmdOutput->cmdName, $cmdOutput->respCode, $cmdOutput->respText,
       $cmdOutput->data, $cmdOutput->isError ? "XX" : "OK", 
       $cmdOutput->isTimeout ? "TMT" : "NO-TMT")

myBkptLabel:

$tagUID = $$("UID?")
$tagUID = Replace($tagUID, "..(?!$)", "$0" + ":")
Print("Tag UID = ", $tagUID)

Exit(0)
```