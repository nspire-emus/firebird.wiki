All the download links will be on the [releases page](https://github.com/nspire-emus/firebird/releases/). This should always have the latest binaries.

### Windows
Download firebird-windows.zip from the above releases page. If you have administrative privileges, you can unzip the firebird folder into your Program Files directory, or you may unzip it into whatever folder you desire. Launch firebird.exe.

### OS X
* If you have [brew cask](http://caskroom.io/), you can simply do: `brew cask install firebird-emu`.
* Otherwise, you can download firebird-mac.dmg, and mount it. Then, drag the app to the Applications folder, or wherever you wish.

### Linux
A binary for x86_64 linux distros and minimal dependencies is provided, just extract the archive and execute "firebird". However, for Arch Linux and openSUSE there are prebuilt packages on
https://software.opensuse.org/download.html?project=home%3AVogtinator%3Afirebird-emu&package=firebird-emu

### Android
Enable developer mode and install the .apk provided on the releases page.
As the mobile UI does currently not provide a way to create a flash image, you have to transfer one from your computer.  
In portrait orientation, swipe the keypad to the left to show the configuration panel and select the boot1 and flash images you uploaded.

### iOS
Two possibilities:
* if your device is jailbroken, you can just download the .ipa file and install it with your preferred method.
* if it is not, or if you want to self-compile it, just follow the [iOS build instructions](https://github.com/nspire-emus/firebird#a-special-case-ios-with-translation-jit-enabled), which will result in installing the app anyway.

In any case, you'll have to transfer the required files (boot1 and flash) from your computer. The easiest way to do so is with iTunes' [file sharing](https://support.apple.com/HT201301).  
Swipe the keypad to the left to show the configuration panel and select the boot1 and flash images you uploaded.

Note: if your phone becomes unresponsive or weird-acting on the first launch, just force reboot, it will launch fine next time. It is apparently due to the not-so-official trick we have to use regarding the JIT.