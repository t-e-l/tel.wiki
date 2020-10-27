### please read carefully before asking any questions!


## TEL is:
- a Termux based launcher for experts
- very powerful and customizable if you know how
- not easy to use if you are not familiar with Termux
- not related to T-UI
- not a replacement for T-UI or tuie!

## Installation:
- If migrating from Termux - backup your Termux data. If already running TEL you can use tel-backup.
- remove Termux and all of its addons. Most addons are not launchable. Do not blame TEL if you forgot to uninstall an addon!
- download TEL [here](https://t-e-l.github.io/)
- The TEL:API app is required for many features!
- grant internet permissions for TEL
- start TEL and follow setup instructions
- restart TEL to finish the setup
- you may wish to run termux-setup-storage to allow access to certain features and link your devices internal storage to TEL's filesystem

## Addons:
- TEL:API: Access Android and Chrome hardware features.
- TEL:Boot: Run script(s) when your device boots.
- TEL:Float: Run TEL in a floating window.
- TEL:Styling: Have color schemes and powerline-ready fonts customize the appearance of the TEL terminal.
- TEL:Tasker:An easy way to call TEL executables from Tasker and compatible apps.
- TEL:Widget: Start small scriptlets from the home screen.

## Parse Error:
- TEL needs min. android 7
- make sure you removed Termux and all addons!
- reboot and try again
- if it still does not work I probably can not help you! Please create a new issue with your log.

## "check termux-api permissions"
- you need to install the TEL:API addon app to use some of the tel commands and status scripts
- run `termux-setup-storage` to grant storage access, your phones storage will be mounted at: ~/storage

## App launcher:
- TEL uses a [modified](https://github.com/t-e-l/tel-app-launcher) app-launcher [script](https://github.com/Neo-Oli/termux-app-launcher). TEL should create and update `.apps` and `.app_names` files automatically. You can also use `tel-applist` to create it manually.
- use `app` to get an interactive list of your apps, or `app [name]` to launch one app directly.

## Dialer:
- TEL leverages the termux-api for most android related functions (such as dialing a contact), you must have both the TEL:api app and the termux pkg termux-api
- use `dialer` to get an interactive list of your contacts, or `dialer [contact]` to call directly.

## Layout:
- layout is powered by tmux (https://wiki.ubuntuusers.de/tmux/)
- please read their documentation carefully before asking questions
- if a layout or hotkey bug occurs, it is likely caused by tmux!
- config at '~/.tmux.conf'

## Updating TEL:
- to update and re-run the setup, hit `tel-setup`
- after you installed a TEL update apk, you should always use `tel-setup` again to setup all updates properly!
- I hope we can simplify this process in the future

## Status:
- all scripts placed in `.tel/status/` get executed by the status script
- you can configure further settings in `~/.tel/configs/`