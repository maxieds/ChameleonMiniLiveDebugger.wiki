# Scripting

*NOTE: This feature is a work in progress. The mini scripting language built into the CMLD app is still under construction and is improving with new releases.* 

## Screenshots of the UI

<img width="250" alt="Scripting main tab" src="https://private-user-images.githubusercontent.com/22165688/558830683-56eaa554-66a6-4ce1-8357-f146c6600c39.png?jwt=eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3NzI3Mjg0MjIsIm5iZiI6MTc3MjcyODEyMiwicGF0aCI6Ii8yMjE2NTY4OC81NTg4MzA2ODMtNTZlYWE1NTQtNjZhNi00Y2UxLTgzNTctZjE0NmM2NjAwYzM5LnBuZz9YLUFtei1BbGdvcml0aG09QVdTNC1ITUFDLVNIQTI1NiZYLUFtei1DcmVkZW50aWFsPUFLSUFWQ09EWUxTQTUzUFFLNFpBJTJGMjAyNjAzMDUlMkZ1cy1lYXN0LTElMkZzMyUyRmF3czRfcmVxdWVzdCZYLUFtei1EYXRlPTIwMjYwMzA1VDE2Mjg0MlomWC1BbXotRXhwaXJlcz0zMDAmWC1BbXotU2lnbmF0dXJlPWMwYzViM2VkZDk2ZTQwZjM0ZTU0MGMxNThiMDc5M2U5MWFmYTE2YjM5NjMxNjE3ZjM2MmNiZTMwZjU0MjRmYzEmWC1BbXotU2lnbmVkSGVhZGVycz1ob3N0In0.8T76RY3dV_4tkP9E9Fv2RXzvMw1HuWsYEu0mmvG9gZc" />&nbsp;<img width="250" alt="Scripting console view" src="" />&nbsp;<img width="250" alt="Scripting settings" src="https://private-user-images.githubusercontent.com/22165688/558827696-b2bacb46-674a-4ae8-a9b5-fa64d818ed78.png?jwt=eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3NzI3MjgxNjcsIm5iZiI6MTc3MjcyNzg2NywicGF0aCI6Ii8yMjE2NTY4OC81NTg4Mjc2OTYtYjJiYWNiNDYtNjc0YS00YWU4LWE5YjUtZmE2NGQ4MThlZDc4LnBuZz9YLUFtei1BbGdvcml0aG09QVdTNC1ITUFDLVNIQTI1NiZYLUFtei1DcmVkZW50aWFsPUFLSUFWQ09EWUxTQTUzUFFLNFpBJTJGMjAyNjAzMDUlMkZ1cy1lYXN0LTElMkZzMyUyRmF3czRfcmVxdWVzdCZYLUFtei1EYXRlPTIwMjYwMzA1VDE2MjQyN1omWC1BbXotRXhwaXJlcz0zMDAmWC1BbXotU2lnbmF0dXJlPWEwZjQ5NzA5Mjc0NzM0M2Y4NjNhNTY2ZTZjMjk0NTBjY2Q0N2NkNmFmZDA2NjJiY2JhNTM5YzJjNDdjNWVlMWImWC1BbXotU2lnbmVkSGVhZGVycz1ob3N0In0.twsE1t7wiR1BIBXOI9ypfxs9bJLjjxtRc_ZSGAqkT4s" />

## Example syntax and mini-language references

The functions that are supported by the integrated ``antlr4`` scripting language can be grepped by browsing [this lexer file](https://github.com/maxieds/ChameleonMiniLiveDebugger/blob/master/app/src/main/java/com/maxieds/chameleonminilivedebugger/ScriptingAPI/ChameleonScriptLexer.g4). Demonstrations of the syntax that is supported by the built-in script parsers are found in 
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
Another sample script is reproduced as follows:
```bash
$sampleKeysList = {{
     "ffffffffffff",
     "a0a1a2a3a4a5",
     "d3f7d3f7d3f7",
     "a0b0c0d0e0f0",
     "a1b1c1d1e1f1",
     "a0a1a2a3a4a5",
     "b0b1b2b3b4b5",
     "4d3a99c351dd",
     "1a982c7e459a",
     "000000000000",
     "d3f7d3f7d3f7",
     "aabbccddeeff"
}}

/* Task 1: Fetch and report the Mifare Classic tag UID: */
$uidResp = $$("SEND_RAW FF CA 00 00 00")
if ($uidResp->isError) {
     Print(">>> Tag did not respond with a UID string.\n")
} else {
     $uidStr = Replace($uidResp->data, "..(?!$)", "$0:")
     Printf(">>> Tag UID: %s\n", $uidStr)
}

/* Task 2: Load Authentication Keys (into reader key slot 00|01): */
$mfKeyStr = Substr($knownKeysList[0], 0, 6)
$chamLoadStr = Sprintf("SEND_RAW FF 82 00 00 06 %s", Replace($mfKeyStr, "..(?!$)", "$0 "))
$chamLoadResult = $$($chamLoadStr)
```