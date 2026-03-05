# Chameleon Mini Live Debugger Wiki

The Chameleon Mini is a hardware tool for NFC debugging, card emulation, security testing, reconnaissance, and general purpose debugging over this interface. These small card-sized NFC emulator devices are able to clone contact-less cards and RFID tags and sniff the raw RF-framed data sent over the interface without the overhead of Android's prohibitive NFC stack.
This application is an interactive NFC debugging and logging tool for Android using the [Chameleon Mini](https://github.com/emsec/ChameleonMini) RevG (and RevE). It is attached to the Android device via a [serial USB](https://github.com/maxieds/ChameleonMiniLiveDebugger/wiki/GettingStarted) cable. Recent versions of the Chameleon boards (>= RevG) have the option to perform LIVE logging with the device where the raw logs are printed to the console in real time. This application provides a portable interface that is designed to be combined with the ``LOGMODE=LIVE`` logging features of the device for on the go and stealth NFC card reader debugging and testing. 

## Anecdotes on this NFC hacker app

Uncle Kevin Mitnick was a good friend of my late husband. An engagement present was to introduce me to his 2600 editor list adjacency pal: *Gucci pet - BEEP, BEEP, BEEP! (tell me more)* Kevin always gave me a hard time about my computer-wise technical skillset, which I always assumed was somewhat sexist in nature. When I finally got to contribute a FOSS "*hacker app*" that people actually use, I decided that for the few women in my room, we should be able to hack in hot pink - if she feels like it. This was the genesis of the "*Chicky*" theme for the CMLD app. I think that this stylized NFC hacker app could easily appear as an accessory in this generation's *Hackers* (the movie). And I'm happy about that.

## Credits and support for the project

The author thanks users, labs and Chameleon Mini device resalers who have donated time and hardware to helping me keep this
CMLD application running at high quality. Donations of Chameleon Mini hardware have been made available to the
developer of this application at free or reduced cost by the following contributors and third parties:
* The **KAOS team** (Kasper and Oswald) and original proprietors of the Chameleon RevG hardware / firmware sources (their [retail site](https://shop.kasper.it/). 
* The **Lab401 team** who have been primary merchants and supporters of the Chameleon Proxgrind RevG revisions (with Bluetooth) and the Tiny variations ([their social media profile](https://www.facebook.com/pages/category/Electronics/Lab401-306470190007231/). 
* **Steve O'Shea** (courtesy of [Advanced Processing Systems Pte Ltd.](https://apsystems.com.sg)) for providing recent bluetooth enabled devices for testing and ensuring forthcoming wireless connection support in the application. 

The nice freeware icons used by the app were obtained from [FlatIcon](flaticon.com) and their
lovely sized transparent PNG enabled conversions of these images to many standard sizes. The GIMP image editor on
Linux has also been used to create custom icons and colored logos for this application.

