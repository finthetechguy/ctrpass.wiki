# First exchange with the desktop app

Open **ctrpass** from your app menu, or run `ctrpass-app`.

The window has three pages: **StreetPass**, **Messages** and **Games**.

## 1. Preferences

Open the main menu and choose **Preferences**.

| Setting | What to set |
| --- | --- |
| Keys -> Key file | The key file from [[Making the key file|Setup-Key-File]]. |
| Messages -> Folder | Where messages are kept. The default is `~/.local/share/ctrpass`. |
| Wireless card -> Mode | Leave on **Automatic** unless exchanges fail. See [[radio modes|Setup-Wireless-Adapter#radio-modes]]. |
| Passed Consoles -> Clear every | Hours between clearing the list of passed consoles and changing the MAC address, which allows StreetPass to happen with an already exchanged console. |
| Background | **Run in background** keeps StreetPass on after the window closes when you press 'StreetPass' -> 'Start'. **Start at login** turns it on when you log in. |

## 2. Choose games

A console only exchanges messages for games both sides have set up. On the **Games** page, choose **Add Game...** and add each game you want to receive messages for, such as StreetPass Mii Plaza. Make sure the game is set to receive. Only games set to receive get new messages.

Games that ctrpass can read and build messages for show **Built-in** or **Plugin** next to them. Messages for other games are still exchanged, but can't be opened in the editor. To add an editor for another game, see [[Plugins]]. Plugins that failed to load are listed under **Plugin Errors** with the reason.

To also send something, add a message to the game's outbox on the **Messages** page. See [[Messages, games and emulators|Setup-Messages-and-Emulators]].

## 3. Start StreetPass

1. Go to the **StreetPass** page.
2. Under **Wireless card**, choose your adapter, make sure it is compatible with active monitor or mixed mode. Wi-Fi on that card stops while StreetPass is on.
3. Choose a **Mode**:
   - **Search and wait** (default, fastest) switches between searching for consoles and waiting to be found.
   - **Search** only searches.
   - **Wait** only waits.
4. Choose **Start**. Enter your password if asked.

On the 3DS, make sure StreetPass is on for the game, close the game or put the console in sleep mode, and keep it near the adapter. A pass usually takes under a minute. The green light on the console turns on when it receives something, then check Notifications to see games that recieved a message and accepted it.

Each console met is listed under **This session**, with the number of messages sent and received.

## 4. Read what arrived

Open **Messages** and choose **Inbox**. Messages are grouped by game. Select one to see its contents, for example the Mii and greeting of a Mii Plaza message.

Next: [[Messages, games and emulators|Setup-Messages-and-Emulators]]
