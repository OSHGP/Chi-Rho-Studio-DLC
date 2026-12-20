# Chi Rho Studio DLC

Optional downloads and catalog files for Chi Rho Studio. The HTML packages are
separate from the application and can be installed from ZIP files.

The catalog admin app generates catalog JSON for supported automatic downloads.
Media packages are manual downloads and do not need catalog entries.

## Media packages

Install in CRS: Settings > Content Libraries > Media > Import Media. Select the package without extracting it. For older CRS versions, save a copy of .chirho-html downloads with a .zip extension.


| Package | Version | Download | SHA-256 Checksum |
| --- | --- | --- | --- |
| Announcements-en-US | 1.0.36 | [Download HTML](https://raw.githubusercontent.com/OSHGP/Chi-Rho-Studio-DLC/main/packages/media/announcements/Announcements-en-US-v1.chirho-html) | 76d3eb562d7e125b3904b62f5dd6582a16fe6705a01b7b504c6d1f22dab72a7f |
| Prayer-List-en-US | 1.0.9 | [Download HTML](https://raw.githubusercontent.com/OSHGP/Chi-Rho-Studio-DLC/main/packages/media/prayer-list/Prayer-List-en-US-v1.chirho-html) | 0c804d9ad4cd73fb7d2f293e64a009cdc0b6e6d55704756a1d029d2fcb057437 |
| Tithes-Offerings-en-US | 1.0.7 | [Download HTML](https://raw.githubusercontent.com/OSHGP/Chi-Rho-Studio-DLC/main/packages/media/tithes-offerings/Tithes-Offerings-en-US-v1.chirho-html) | c73f5759b042593a58dfa75da0293063e7e8ac872911c870a219da1f34ed3d35 |

Select a package link to download its ZIP directly. If GitHub shows the file
page instead, choose **⋯ → Download** (or use GitHub's **Ctrl+Shift+S** shortcut
while viewing that file).
In Chi Rho Studio, open **Libraries → Media** and import the ZIP as Custom HTML.
The README inside each ZIP explains its controls. Churches may also unzip a
package to study or adapt it as an authoring example.

The [SHA-256 checksums](SHA256SUMS) cover these exact packages. After cloning this
repository, run `sha256sum -c SHA256SUMS` from its root to verify all three.
Checksums must be regenerated when a ZIP changes; the release downloads must
match the same bytes. These packages do not update automatically after import.

## Image collections

Install in CRS: Settings > Content Libraries > Backgrounds & Cards > Install Packages. Individual image files use Add Images. For older CRS versions, save a copy of .chirho-bcc downloads with a .zip extension.


| Package | Version | Download | SHA-256 Checksum |
| --- | --- | --- | --- |
| Demo Hill Collection | 1.0.1 | [Download Collection](https://raw.githubusercontent.com/OSHGP/Chi-Rho-Studio-DLC/main/packages/backgrounds_and_cards/packages/oshgp.images.2848e74c29f047d8/Demo-Hill-Collection-v1.chirho-bcc) | 6ba368d8beb819bf460f727f7ddf86eb36fe51f7e0912cbeddad6b135e4ebe4b |
| Demo Frame Collection | 1.0.1 | [Download Collection](https://raw.githubusercontent.com/OSHGP/Chi-Rho-Studio-DLC/main/packages/backgrounds_and_cards/packages/oshgp.images.9be4ba02332d4146/Demo-Frame-Collection-v1.chirho-bcc) | 11b1228f32ae69b15e1d0a5e7438e21a2c0f05525c4dbd220e6e1f04a11288ee |
| Background & Card | 1.0.0 | [Download Collection](https://raw.githubusercontent.com/OSHGP/Chi-Rho-Studio-DLC/main/packages/backgrounds_and_cards/packages/oshgp.images.7e43350e4e774228/Background-Card-v1.chirho-bcc) | 48c2f998a350045e404e72a143b6be811e4c975a693e384af5bb6bd5ce9e3a10 |

## Background packages

Install in CRS: Settings > Content Libraries > Backgrounds & Cards > Install Packages.


| Package | Version | Download | SHA-256 Checksum |
| --- | --- | --- | --- |
| Quiet Cloud Tunnel | 1.0.2 | [Download Background](https://raw.githubusercontent.com/OSHGP/Chi-Rho-Studio-DLC/main/packages/backgrounds/oshgp.cloud_tunnel.canvas/oshgp.cloud_tunnel.canvas-v1.chirho-background) | a126722488013ae6e50d57b7d28d2aa657d16659adb5507d648d57740fcbe644 |
| Gentle Rain | 0.2.2 | [Download Background](https://raw.githubusercontent.com/OSHGP/Chi-Rho-Studio-DLC/main/packages/backgrounds_and_cards/packages/oshgp.gentle_rain_test/oshgp.gentle_rain_test-v0.chirho-background) | 92a4f5d8e2cf83833b649e2c22da1773fb38a76db59f8c0d9f99572f3951a6af |
| Single Color | 1.0.1 | [Download Background](https://raw.githubusercontent.com/OSHGP/Chi-Rho-Studio-DLC/main/packages/backgrounds_and_cards/packages/oshgp.single_color/oshgp.single_color-v1.chirho-background) | f3bdebaddae6e546e25b5c64ef24bc7233995ed4b97dac3a7a6904dac29bbd6a |
