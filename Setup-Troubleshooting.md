# Troubleshooting

## Scanning finds no consoles

- Check StreetPass is on for at least one game on the 3DS (System Settings -> Data Management -> StreetPass Management).
- Wireless must be on, and the console should be on the HOME Menu or in sleep mode. Many games pause StreetPass while running.
- Move the adapter closer to the console.
- Check the card supports active monitor or mixed mode. See [[Choosing a Wi-Fi adapter|Setup-Wireless-Adapter]].
- The adapter may be connected to a network. Disconnect it, or use `--force`.

## The console is found but nothing is exchanged

- Both sides need a game in common. The scan shows the console's games. Set one of them to receive in ctrpass, or add a message to its outbox.
- ctrpass and the console only pass once until passed consoles are cleared. Use **Preferences -> Passed Consoles -> Clear now**, or `ctrpass store rotate`. The 3DS also limits how often it passes with the same console.
- The game's inbox in ctrpass may be full. Delete some inbox messages.
- If the card is in Standard mode and exchanges stall, try **Compatibility** (`--radio-mode mixed`). Keep the console's channel in mind: Compatibility uses channel 1 only.
- Try the other role: **Wait** instead of **Search**, or `--role wait`.

## Errors

| Message | Cause and fix |
| --- | --- |
| `needs root or CAP_NET_ADMIN and CAP_NET_RAW` | Radio commands need root. Run them with `sudo`. |
| `no key file: pass --keys or set CTRPASS_KEYS` | Name the key file with `--keys` or the `CTRPASS_KEYS` variable. |
| `slot0x2EKeyN or slot0x2EKeyX/KeyY missing` | The key file lacks the slot `0x2E` key. Start from a full `aes_keys.txt`. |
| `streetpassHmacKey missing` | Run `ctrpass keys --module code.bin`. |
| `no key string found; is the module still encrypted?` | `code.bin` is still encrypted or compressed. Extract the decrypted, decompressed `.code` again. |
| `... is not N hex bytes` | An entry in the key file has the wrong length or bad characters. |
| `... is in mixed mode, so only channel 1 is used` | Not an error. The card does not support active monitor mode. |
| App: **The key file has no key for this game** | Add the game's signing key with `ctrpass keys --titles`. |
| App: **Close *emulator* first** | Close the emulator before copying the inbox to it. |
| `no title "..."; see title list` | No plugin for that game is loaded. Check the name or title ID with `ctrpass title list`, and plugin errors with `ctrpass plugins list`. |
| `... would not keep this message: ...` | A value is outside what the game accepts. The message lists each problem. |
| App: **Plugin Errors** on the Games page | A plugin file failed to load. Fix or remove the file, or try it with `ctrpass plugins check FILE`. See [[Plugins]]. |
| App: **No emulator found** | No supported emulator data folder was found. Use `ctrpass export DEST` with the folder. |

## My Wi-Fi stopped working

ctrpass takes over the adapter while it runs and puts it back when it stops. If the process was killed, the card can be left down, still unmanaged by NetworkManager, or with an extra monitor interface. Unplug and replug the adapter, or reset it:

```sh
sudo ip link set wlan1 up
sudo nmcli device set wlan1 managed yes
iw dev
```

Remove any extra monitor interface `iw dev` lists for the card with `sudo iw dev NAME del`.
