# Messages, games and emulators

## How messages are kept

ctrpass keeps messages in a store folder, by game:

- **Inbox**: messages **received** from consoles, or imported.
- **Outbox**: messages ctrpass **sends** every console it passes.

A game takes part in an exchange when it has a message in its outbox, or when it is set to receive and its inbox has room. A message whose signature is invalid is not sent.

## Sending a message

### Desktop app

On the **Messages** page, choose **Outbox**, then **New Message** and pick the game. Fill in the fields and save. For StreetPass Mii Plaza this includes the Mii, greeting and featured software. If the game already has a message to send, ctrpass asks whether to replace it or keep both.

Building a signed message needs the game's signing key in the key file. The app shows a notice when the key is missing. See [[Making the key file|Setup-Key-File]].

### Command line

```sh
# Build a Mii Plaza message from the store's identity and add it to the outbox
ctrpass --keys aes_keys.txt plaza build -o plaza.bin
ctrpass store add plaza.bin

# Show a message, its Mii and icon
ctrpass --keys aes_keys.txt plaza show plaza.bin
```

`ctrpass plaza build --help` lists every field you can set. `ctrpass title list` shows the other games ctrpass can build messages for.

## Importing messages from a console

You can bring in the messages and signing keys from your console's CEC data save partition, a CEC folder, or a single message file.

- **App:** Messages page menu → **Import File…** or **Import Folder…**
- **Command line:**

  ```sh
  ctrpass import cec-save.bin --dry-run
  ctrpass import cec-save.bin
  ```

  `--to inbox` or `--to outbox` puts every message in one box instead of the box it came from.

## Copying the Inbox to an emulator

ctrpass can deliver received messages into the StreetPass folder of Azahar, Citra, etc. The emulator must already have a StreetPass folder, so start the game in the emulator once with StreetPass set up first. Close the emulator before copying.

- **App:** Messages page menu → **Copy Inbox to Emulator**, then choose the emulator.
- **Command line:**

  ```sh
  ctrpass export --dry-run
  ctrpass export
  ```

  ctrpass finds the emulator's data folder by itself when only one emulator is installed. Otherwise pass its data folder or CEC folder as `DEST`. `--title` limits the copy to one game, and `--box outbox` copies the outbox instead.

After copying, start each game in the emulator. The game collects its new messages the same way it does after a real pass.

```mermaid
flowchart LR
    C1[3DS consoles] <-->|StreetPass| S[(ctrpass store)]
    CS[CEC save or folder<br/>from your 3DS] -->|import| S
    S -->|export| E[Emulator<br/>StreetPass folder]
    A[App or ctrpass plaza build] -->|outbox| S
```

Next: [[Troubleshooting|Setup-Troubleshooting]]
