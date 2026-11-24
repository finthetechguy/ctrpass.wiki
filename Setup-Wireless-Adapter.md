# Choosing a Wi-Fi adapter

A 3DS does not join a normal Wi-Fi network for StreetPass. It sends and listens for raw 802.11 frames on channels 1, 6 and 11. To take part, ctrpass needs a card that can:

- **listen in monitor mode**, to hear the probes nearby consoles send.
- **inject frames**, to answer them and carry out the exchange.

Scanning works with monitor mode alone. Exchanging needs both.

## Checking your card

List your wireless interfaces:

```sh
iw dev
```

Then check what the card supports. Replace `phy0` with your phy# interface from the command above.

```sh
iw phy phy0 info | grep -A12 "Supported interface modes"
iw phy phy0 info | grep -i "active monitor"
```

Look for:

- `monitor` in the supported interface modes. Without it, ctrpass cannot be used with this card.
- `Device supports active monitor (which will ACK incoming frames)`. Cards with this line can use the **Standard** mode (the `active` radio mode) on every channel.

> [!IMPORTANT]  
> Some adapters, such as certain Realtek adapters, do not succeed in exchanges in mixed-mode in newer kernels, try downgrading/using an LTS kernel if you encounter problems.

## Radio modes

ctrpass sets the card up in one of two ways:

| App name | CLI `--radio-mode` | How it works | Channels |
| --- | --- | --- | --- |
| Standard | `active` | One monitor interface in active monitor mode, which acknowledges frames sent to its address. | 1, 6, 11 |
| Compatibility | `mixed` | A plain monitor interface plus a station interface that does the acknowledging. Works with more cards. | 1 only |
| Automatic | `auto` (default) | Standard when the card supports it, otherwise Compatibility. | |

A 3DS looks for other consoles on all three channels, so Compatibility mode still passes, only a little less often.

## Tips

- A separate USB adapter is the easiest setup. Your main Wi-Fi stays connected while the adapter runs StreetPass.
- If the card is connected to a network, ctrpass refuses to take it over. Disconnect it first, or use `--force` on the command line.
- If NetworkManager or iwd manages the card, ctrpass releases it from them while running and hands it back when it stops.
- Keep the adapter within a few metres of the console for the first test.

Next: [[Making the key file|Setup-Key-File]]
