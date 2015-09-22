All the download links will be on the [releases page](https://github.com/nspire-emus/firebird/releases/). This should always have the latest binaries.

### Windows
Download firebird-windows.zip from the above releases page. If you have administrative privileges, you can unzip the firebird folder into your Program Files directory, or you may unzip it into whatever folder you desire. Launch firebird.exe.

### OS X
* If you have [brew cask](http://caskroom.io/), you can simply do: `brew cask install firebird`.
* Otherwise, you can download firebird-mac.dmg, and mount it. Then, drag the app to the Applications folder, or wherever you wish.

### Linux
A binary for x86_64 linux distros and minimal dependencies is provided, just extract the archive and execute "firebird". However, for Arch Linux and openSUSE there are prebuilt packages on
https://build.opensuse.org/package/show/home:Vogtinator/firebird
Click on your distro on the right side and add the link target of "Go to download repository" as a repository in your package manager. Then you can install firebird. This way, you'll also receive updates directly.

### Android
Enable developer mode and install the .apk provided on the releases page.
As the mobile UI does currently not provide a way to create a flash image, you have to transfer one from your computer. In portrait oritentation, swipe the keypad to the left to show the configuration panel and select the boot1 and flash images you uploaded.

### iOS
Two possibilities:
* if your device is jailbroken, you can go ahead and download&install the .ipa with your preferred method.
* if it is not, or if you want to self-compile it, just follow the [iOS build instructions](https://github.com/nspire-emus/firebird#a-special-case-ios-with-translation-jit-enabled), which will result in installing the app anyway.