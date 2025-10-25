## Introduction
XIChat is a standard Windower 4 addon, and as such it follows the standard addon installation procedure. That said, it's worth noting that this addon is just the client-side of the XIChat platform and you will not be able to leverage the full feature set without a valid license.

The following sections outline how to get the addon installed, licensed, and autoloaded.

## Addon Installation

1. Download the _XIChat-X.Y.Z.zip_ file from the latest release on our [Releases](https://github.com/Kaiconure/XIChat/releases) page. You'll find it in the _Assets_ section after the release notes.
2. Find your Windower 4 installation folder. This will typically be `C:\Program Files (x86)\Windower4` or `C:\Windower4`, but you may have chosen a custom path outside of these options.
3. Within the `Windower4` folder from #2 above, you will find an `addons` subfolder. Extract your recently downloaded XIChat ZIP file **directly** into the `addons` folder. 
4. If you've already got your license installed, you can run `//lua r xichat` in the FFXI chat window to reload XIChat. Otherwise, continue following the instructions in this wiki.

These steps should be repeated for any addon updates in the future.

> **Hint** You'll know the installation was done correctly if you see a Lua file at `Windower4/addons/XIChat/XIChat.lua`.

> **Important** When performing future addon updates, please ignore any warnings about being unable to overwrite a .DLL file. This file can be safely skipped, and older versions will be automatically cleaned up later.

## License Installation

XIChat licenses are keyed to specific characters/toons and linkshells. You can have multiple licenses per character, or multiple licenses for different characters, but each one will *only* work for a specific combination. 

If your character is _Kaladin_ and his linkshell is _TheWindrunners_, _only_ messages sent to _TheWindrunners_ while you're signed in as _Kaladin_ will be broadcast.

License installation is simple:

1. Ensure that you have your license file. It will be a JSON file named after your character, such as `Kaladin.json`.
2. Identify your XIChat addon installation folder. This will be under `Windower4/addons/XIChat`.
3. Within your XIChat addon installation folder, there will be a `licences` subfolder. Copy your license JSON file into this folder.
4. Reload XIChat by typing the following command into the FFXI chat window: `//lua r xichat`

At this point, you'll be running with your new license file. Appropriate linkshell messages will be routed to your configured destination(s), such as Discord or Slack.

## Load XIChat Automatically
Once you're fully configured and licensed, you'll probably want to have XIChat load automatically when you start FFXI. To do so, you'd just add the load command to your Windower4 init.txt file.

1. Identify your Windower folder, and click in to the `scripts` sub folder.
2. Find the `init.txt` file, and open it in your favorite text editor. Visual Studio Code, Notepad++, or plain old Notepad will suffice. Don't use a rich text editor like Microsoft Word, as it will likely corrupt the file in an attempt to format its layout.
3. Jump down to the bottom of the file, and add a new line with the following text: `lua load xichat`
4. Save and close the file.

From now on, XIChat will be loaded automatically shortly after you agree to terms when launching the main game window. 

If you are _already_ playing the game at this point, you can manually load the addon for now by typing `//lua r xichat` into the FFXI chat window. Note that Windower commands typed into the game itself need the leading slash characters (`//`) whereas commands typed into scripts, the Windower console, or init.txt do not.

## Personal Message Filters
XIChat 1.2.0 introduced the concept of _personal messages_. These are non-linkshell messages which can trigger notifications to you specifically. XIChat 1.2.1 then introduced an exclusion list, allowing you to suppress specific types of messages from sending alerts. This could be done for any number of reasons, but some examples include:

- There are notification types you don't care about. Who cares if I get examined, anyway?
- Certain messages have become too spammy (getting bot slapped, etc.)
- Multiboxers probably don't want multiple copies of the same message being delivered (several toons in a party, etc.)

Filters are added under your specific toon's personal configuration within your license file, in a JSON array named `exclude`. For example, the following would exclude party and emote notifications for Kaladin on the Alexander server:

```
"personal": {
  "Kaladin@Alexander": {
    "api_key": "Kaladin-ABCDEFOMGWTFLOL",
    "exclude": ["party", "emote"]
  }
}
```

Valid filter types are as follows:

- `defeat` - KO and recovery from KO.
- `emote` - Anyone in your party receives an emote.
- `examine` - You have been examined (/check).
- `party` - A message has been sent to your party chat.
- `tell` - You've sent or received a tell.
- `zone` - You have changed zones or entered your mog house.

More options may become available in the future as the overall message types supported by XIChat grows.

## Ignore List
XIChat 1.2.4 added the ability to put senders (for tells, it's techincally both senders _and_ recipients) onto a notifications ignore list. These are people whose interactions should _not_ result in external notifications. Maybe you want tells, but not from that one really chatty person from LS. Or maybe you want to see emotes, but not from that specific bot slapper who doesn't like how you cleave.

Ignore list entries are added under your specific toon's personal configuration within your license file, in a JSON array named `ignore_from`. For example, the following would suppress messaging from _Amaram_ and _Sadeas_ for our Kaladin toon:

```
"personal": {
  "Kaladin@Alexander": {
    "api_key": "Kaladin-ABCDEFOMGWTFLOL",
    "exclude": ["party"],
    "ignore_from": ["Amaram", "Sadeas"]
  }
}
```

It's as simple as that. As shown in the above example, this works perfectly well with the general message type exclusion filters discussed above.