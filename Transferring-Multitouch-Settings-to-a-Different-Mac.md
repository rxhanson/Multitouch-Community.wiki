## Transferring your License

Current licenses of Multitouch can be active on 3 Macs at a time.

To remove a license from a Mac, for use on another Mac:
1. Open the About window (Help | About Multitouch in the status bar menu)
1. Click **Deactivate License**

## Transferring your settings

Multitouch gestures and keyboard shortcut configurations are **automatically synchronized via iCloud**, although there are some minor parts of the configuration that do not automatically synchronize, like bash commands if you have those configured.

If you do not wish to synchronize via iCloud, you can disable this functionality using a terminal command on your initial device:

`defaults write com.brassmonkery.Multitouch iCloudOverride -bool true`

Then copy over the plist that holds all of the Multitouch configuration to the new device. It's located at 

`~/Library/Preferences/com.brassmonkery.Multitouch.plist`
