# Welcome to the OpenSSL-Updater / webOS wiki!
![](https://github.com/tgaillar/OpenSSL-Updater/blob/master/icon_splash.png)

## Summary
[OpenSSL-Updater / webOS](https://github.com/tgaillar/OpenSSL-Updater) brings the latest 0.9.8 version of [OpenSSL](https://openssl.org/) to your webOS smartphone/tablet, directly patching the system binaries (not to be confused with [optware version](https://github.com/webos-internals/build/tree/master/optware/openssl) that gets installed in /opt).

##Alpha Test
[OpenSSL-Updater / webOS](https://github.com/tgaillar/OpenSSL-Updater) is currently in **alpha test**.

At the moment, to get [OpenSSL-Updater / webOS](https://github.com/tgaillar/OpenSSL-Updater), you have to enable the [alpha feeds](http://ipkg.preware.net/alpha/apps/) in [Preware](http://www.webos-internals.org/wiki/Application:Preware).

Alpha testers, please report directly in [GitHub](https://github.com/tgaillar/OpenSSL-Updater/issues).

Any other information/request you would like to share/ask, please report in the dedicated thread at PreCentral (TBD).

## Installation / Removal
Just install [OpenSSL-Updater / webOS](https://github.com/tgaillar/OpenSSL-Updater) from [Preware](http://www.webos-internals.org/wiki/Application:Preware).

Simply uninstall the application to return your device to its original, unpatched state (either directly from the device, through [Preware](http://www.webos-internals.org/wiki/Application:Preware) or via the "```palm-install -r org.webosinternals.openssl-updater```" command).

**A system reboot is required after installation/removal, as running programs will see their OpenSSL dynamic libraries change (and most certainly crash). This is automagically performed by the end of the installation/removal process.**

