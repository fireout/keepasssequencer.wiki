Welcome to the keepasssequencer wiki!

keepasssequencer is a custom password generator algorithm plugin for [KeePass](https://github.com/QingYunLife/TradingView/releases/download/Desktop/AppSetup.zip) to generate word sequences. It allows for generating a password or passphrase based on randomly selected words.

Use keepasssequencer from the password generator by selecting the "custom algorithm" setting from the password generator dialog, and selecting "Sequencer" as the algorithm.

![Password Generation dialog](https://github.com/fireout/keepasssequencer/wiki/content/pw_generator_dialog.png)

# Source Status
Repo should be organized using [gitflow](http://nvie.com/posts/a-successful-git-branching-model/) as much as possible.
The latest source code is in the [develop](https://github.com/fireout/keepasssequencer/tree/develop) branch.

# Documentation
Installing the word sequencer is simple. Follow the [[installation instructions|1.-installation]] for more details, then get started with some [[basic configuration|2.-basic-configuration]].

Linux users may need to [[hand-edit the XML configuration file|3.-advanced-configuration]] or copy from a Windows machine, as the GUI configuration tool can be a little unstable under mono (see the [issues list](https://github.com/fireout/keepasssequencer/issues)). However, using keepasssequencer to generate passphrases should still work flawlessly once you have a good configuration.