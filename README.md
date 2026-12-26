# Velvet IO

Velvet IO is a Linux gateway between SDI, NDI, and SRT. It uses Blackmagic DeckLink cards and serves a web dashboard for routing, monitoring, and runtime control.

Each SDI connector can run its own channel. Audio is 8-channel PCM. Fill and key can be paired. A test pattern generator can publish to NDI, SDI, or both.

## How it works

The dashboard lists the channels and the hardware. A channel is one of:

- **SDI → NDI.** A DeckLink input becomes an NDI source. Video is 8-bit UYVY, or 10-bit v210 converted to P216.
- **SDI Fill+Key → NDI.** Two inputs, fill video and key luma, become one NDI stream with alpha.
- **NDI → SDI.** An NDI source plays out on a DeckLink output. The channel reconnects if the source disappears, and it follows a resolution or frame-rate change. An optional second NDI source can replace the audio, with its own delay.
- **NDI → SDI Fill+Key.** One NDI source is split to two DeckLink outputs, fill and key.
- **Test pattern.** Color bars, a moving box, an AV sync marker, or bars and a grid, with configurable audio.
- **SDI → SRT** and **NDI → SRT.** The picture is encoded as H.264 with up to two AAC stereo pairs, muxed as MPEG-TS, and sent over SRT.

NDI → SDI channels can use the NDI SDK frame synchronizer and the NDI 6.4 receive buffer. The receive buffer holds incoming video and audio for a set number of milliseconds so network jitter does not break the SDI clock. The Diagnostics page shows SRT latency.

The first start without a license keeps the channels open for five days. A license is one signed line for that computer. Paste it under **Settings**. The machine id is shown there. After the expiry date the channels stay open for seven more days, then they stay closed. The dashboard remains available. Saving a license does not start the channels again: start them from the dashboard.

## Requirements

| Requirement | Notes |
|-------------|--------|
| System | Ubuntu 26.04, 64-bit |
| Card | Blackmagic DeckLink |
| Driver | Blackmagic Desktop Video, installed separately |
| Network | `apt` access during installation, then the network used for NDI or SRT |
| SRT | CPU encoding with libx264, or an Intel GPU with VA-API |

The package includes the NDI 6.4 runtime and loads that copy at startup. The target machine does not need a compiler, the DeckLink SDK, or the NDI SDK.

## Install

Download `velvet-io-1.2.18.tar.gz` from the [releases](https://github.com/Velvet-Circuits/Velvet_IO/releases/latest).

```bash
tar xf velvet-io-1.2.18.tar.gz
cd velvet-io-1.2.18
sudo ./install-machine.sh
```

The installer:

1. installs the runtime libraries, including libx264 and the VA-API drivers used by SRT;
2. installs Blackmagic Desktop Video if the packages are in `vendor/`, and otherwise asks you to install the driver from Blackmagic;
3. installs the Velvet IO package, replacing a previous `ndi-gateway` install and keeping the operator NDI configuration;
4. starts `velvet-io.service` when Desktop Video is present.

The dashboard is at [http://localhost:8080/](http://localhost:8080/). From another computer on the network, use the same port and this machine's IP address.

On a desktop session, open **Velvet IO** from the application menu. That starts the service if needed and opens the dashboard, without a terminal. The notification icon can open the dashboard, start Velvet IO, or quit it.

Service logs:

```bash
journalctl -u velvet-io -f
```

To upgrade, install the new archive the same way. The package replaces the previous Velvet IO install.

The `.deb` alone is also on the release page, for a machine that already has the runtime libraries and Desktop Video:

```bash
sudo apt-get install ./velvet-io_1.2.18_amd64.deb
sudo systemctl enable --now velvet-io
```
