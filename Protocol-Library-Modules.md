# Library Modules

The `ctrpass` crate implements the protocol in layers that match the [Protocol Overview](Protocol-Overview). The protocol code is platform-neutral. It never runs system commands or opens network interfaces. It reaches the air only through the `Radio` trait (see [Radio Interface](Protocol-Library-Radio)). The one exception in the crate is `radio::linux`, the Linux implementation of that trait. It is compiled only on Linux, no other module depends on it, and it is covered separately on [Linux Backend](Protocol-Linux-Backend).

The same crate is used by the command-line tool, the Python bindings and, through them, the desktop app.

## Module map

```mermaid
flowchart TB
    exchange["exchange: passes against a store"] --> link["link: one pass, roles and timing"]
    exchange --> store["store: CEC folder, state, peer book"]
    exchange --> radio["radio: Radio trait"]
    scan["scan: find nearby consoles"] --> radio
    scan --> ie
    link --> ie["streetpass::ie: discovery frames"]
    link --> linkkey["streetpass::linkkey: link key"]
    link --> service["streetpass::service: service records"]
    link --> ccmp["wifi::ccmp"]
    link --> yy["yy: segments and session"]
    link --> object["cec::object: exchange objects"]
    yy --> object
    object --> envelope["cec::envelope"]
    envelope --> container["cec::container"]
    store --> container
    store --> identity["identity: seed to MAC and Mii identity"]
    export["export: import and delivery"] --> store
    export --> container
    title["title: editable title bodies"] --> plaza["plaza: Mii Plaza body"]
    plaza --> mii["mii: record and wrap"]
    plaza --> icon["cec::icon"]
    title --> container
    ie --> frame["wifi::frame"]
    ccmp --> frame
    radio --> radiotap["wifi::radiotap types"]
    linkkey --> keys["keys"]
    mii --> keys
```

## Modules

| Module | Role | Protocol page |
|---|---|---|
| `wifi::frame` | 802.11 MAC header and information elements | [802.11 Frames and CCMP](Protocol-Frames-and-CCMP) |
| `wifi::ccmp` | CCMP encrypt and decrypt for three-address data frames | [802.11 Frames and CCMP](Protocol-Frames-and-CCMP) |
| `wifi::radiotap` | Radiotap parse on receive, build on send | [802.11 Frames and CCMP](Protocol-Frames-and-CCMP) |
| `wifi` | Channel and frequency conversion | [Discovery](Protocol-Discovery) |
| `streetpass::ie` | Build and classify probe, offer, accept, directed probe, link-up | [Discovery](Protocol-Discovery), [Link Setup](Protocol-Link-Setup) |
| `streetpass::service` | Service records, pairing rules, fitting into a budget | [Discovery](Protocol-Discovery) |
| `streetpass::linkkey` | Link key derivation | [Link Setup](Protocol-Link-Setup) |
| `yy::frame` | YY segment encode, parse, and object splitting | [YY Transport](Protocol-YY-Transport) |
| `yy::session` | YY state machine: connections, ACKs, resends, turn taking | [YY Transport](Protocol-YY-Transport) |
| `cec::object` | Exchange objects, title lists, message list, verdicts | [Exchange Objects](Protocol-Exchange-Objects) |
| `cec::envelope` | Envelopes | [CEC Messages](Protocol-CEC-Messages) |
| `cec::container` | Containers, extension headers, signing | [CEC Messages](Protocol-CEC-Messages) |
| `cec::icon` | Tiled RGB565 icons | [CEC Messages](Protocol-CEC-Messages) |
| `link` | One pass: discovery, link setup, the session, and answering objects | [Link Setup](Protocol-Link-Setup), [Exchange Flow](Protocol-Exchange-Flow) |
| `exchange` | Runs a pass on a radio against a store; chooses and files messages | [Library Data Flow](Protocol-Library-Data-Flow) |
| `scan` | Listens on each channel and reports consoles | [Discovery](Protocol-Discovery) |
| `radio` | The `Radio` trait and `Received` frame | [Radio Interface](Protocol-Library-Radio) |
| `radio::pcap` | Reads classic pcap files | [Radio Interface](Protocol-Library-Radio) |
| `radio::linux` | Linux backend, built only on Linux | [Linux Backend](Protocol-Linux-Backend) |
| `store` | Console-shaped message store with ctrpass state and a peer book | [Store](Protocol-Library-Store) |
| `identity` | MAC, creator MAC and Mii features from a 32-byte seed | [Store](Protocol-Library-Store) |
| `export` | Reads save images, folders and message files; delivers into CEC folders | [Import and Export](Protocol-Library-Export) |
| `keys` | Key file parsing, key scrambler, HMAC key search | [Keys](Protocol-Keys) |
| `mii` | Mii record fields, validation, CRC, AES-CCM wrap | [Mii Records](Protocol-Mii-Records) |
| `plaza` | Mii Plaza body fields | [Mii Plaza Messages](Protocol-Mii-Plaza) |
| `title` | Field descriptions for editable titles; builds signed messages | [Mii Plaza Messages](Protocol-Mii-Plaza) |
| `games` | Names of known StreetPass titles | |
| `sim` | Simulated console, internal to the crate | [Simulated Console](Protocol-Library-Simulation) |

## Design points

### Sans-IO core

`link::Link` and `yy::session::Session` do no I/O and read no clock. The caller passes in each received frame or segment with the current time, calls `poll(now)` to run timers, and takes queued output with `take_output()`. This keeps the protocol logic independent of the radio and of real time. The same code runs against a real radio, a capture, or the [simulated console](Protocol-Library-Simulation).

```mermaid
flowchart LR
    caller["Caller loop"] -->|"on_frame(frame, info, now, host)"| link["Link"]
    caller -->|"poll(now)"| link
    link -->|"take_output(): frames and rates"| caller
    link -->|"take_events()"| caller
    link -->|"choose, admit"| host["Host trait"]
```

### The Host trait

`link` knows nothing about where messages are kept. It asks a `Host` two questions:

| Method | Asked when | Answer |
|---|---|---|
| `choose(peer, services)` | A console engages | A `Plan` (services and messages to trade) or `None` to leave it alone |
| `admit(offer)` | The console's offer arrives | A verdict code per title |

`exchange::StoreHost` answers from a [Store](Protocol-Library-Store). Another host could answer from anything else.

### Events

`Link` reports what happened as events: `Engaged`, `Declined`, `LinkUp`, `Abandoned` with a reason, `Finished`, and `Session` notes for resends, give-ups, refused objects and repeats.

### Errors

The library has one error type with these kinds: key file, format, authentication, busy (store locked), no room, key conflict, and I/O.
