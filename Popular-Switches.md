This page is a compilation of information about Ethernet switches extracted from compatibility reports by users in order to consider purchasing a switch for myself. It may be useful to you as well :)

***Note***: When you are going to try my drivers, I strongly recommend starting from a direct connection(cross-link with PC) setup before buying expensive switches.

* Users
  * "*": Using [RealTek drivers](https://github.com/bb-qq/r8152)  = almost 2.5GBbE environment
  * "%": Using [Aquantia drivers](https://github.com/bb-qq/aqc111) = almost 5GbE or 10GbE environment

| Product                                     | Ports<br/>(RJ45 only, or RJ45/SFP exclusive)| Ports<br/>(SFP only)| Note | Users |
|---------------------------------------------|-------------------------------|---------------------|------|-------|
| [QNAP QSW-2104-2T](https://amzn.to/3rEvtuE) | 2x 10GbE RJ45,<br/>4x 2.5GbE  |                     | Looks good for 5GbE users, but no stock | |
| [QNAP QSW-1105-5T](https://amzn.to/3An6K1Q) | 5x 2.5GbE                     |                     | Broadcom BCM53161 Chipset | [*](https://github.com/bb-qq/r8152/issues/30#issuecomment-856534231) [*](https://github.com/bb-qq/r8152/issues/38) [*](https://github.com/bb-qq/r8152/issues/103) [*](https://github.com/bb-qq/r8152/issues/106) [*](https://github.com/bb-qq/r8152/issues/138) [*](https://github.com/bb-qq/r8152/issues/112) [*](https://github.com/bb-qq/r8152/issues/142) |
| [QNAP QSW-M408-2C](https://amzn.to/3tRBEy8) | 2x 10GbE SFP+/RJ45,<br/>8x 1GbE | 2x 10GbE SFP+ | | [*](https://github.com/bb-qq/r8152/issues/119) |
| [QNAP QSW-M408-4C](https://amzn.to/3GZ2DeL) | 4x 10GbE SFP+/RJ45,<br/>8x 1GbE |                 | | [%](https://github.com/bb-qq/aqc111/issues/14) [%](https://github.com/bb-qq/aqc111/issues/30) |
| [QNAP QSW-M804-4C](https://amzn.to/35ki1EN) | 4x 10GbE SFP+/RJ45,<br/>4x 10GbE RJ45 |         | | |
| [QNAP QSW-308-1C](https://amzn.to/3KDw7AY)  | 1x 10GbE SFP+/RJ45,<br/>8x 1GbE  | 2x 10GbE SFP+ | |
| [Mikrotik CRS305-1G-4S+IN](https://amzn.to/3fNdcp9) | 1x GbE       | 4x 10GbE SFP+            | ROUTER<br/> Cost performance is good for SFP+/DAS cable environment | [*](https://github.com/bb-qq/r8152/issues/7) [*](https://github.com/bb-qq/r8152/issues/51) |
| [MikroTik RB5009UG+S+IN](https://amzn.to/3v7H7km)   | 7x GbE,<br/>1x 2.5GbE       | 1x 10GbE SFP+            | ROUTER | |
| [TP-LINK TL-SG105-M2](https://amzn.to/3fMSbuT) | 5x 2.5GbE        |                        | | [*](https://github.com/bb-qq/r8152/issues/164) [*](https://github.com/bb-qq/r8152/issues/182) [*](https://github.com/bb-qq/r8152/issues/180) |
| [TRENDnet TEG-S350](https://amzn.to/3JNpGvt) | 5x 2.5GbE | | | [*](https://github.com/bb-qq/r8152/issues/135#issuecomment-1094271579) [*](https://github.com/bb-qq/r8152/issues/161#issue-1031865602) [*](https://github.com/bb-qq/r8152/issues/184#issue-1102996351) |
| [TRENDnet TEG-S380](https://amzn.to/3JTuSxS) | 8x 2.5GbE | | | [*](https://github.com/bb-qq/r8152/issues/135#issuecomment-1121702196) [*](https://github.com/bb-qq/r8152/issues/222#issue-1247471851) |
| [TRENDnet TEG-S762](https://amzn.to/3JNpGvt) | 2x 10GbE RJ45,<br/>4x 2.5GbE | | expensive than QNAP QSW-2104-2T | |
| [TRENDnet TEG-S750](https://amzn.to/3JNpGvt) | 5x 10GbE RJ45 | | | |
| [TRENDnet TEG-S708](https://amzn.to/3BW6d9I) | 8x 10GbE RJ45 | | | |
| [Netgear MS510TX](https://amzn.to/3AqCG5p)  | 1x 10GbE SFP+/RJ45,<br/>2x 5GbE,<br/>2x 2.5GbE 8x 1GbE |  | | [*](https://github.com/bb-qq/r8152/issues/58) [*](https://github.com/bb-qq/r8152/issues/43) [*](https://github.com/bb-qq/r8152/issues/44) |
| [Netgear GS110MX](https://amzn.to/3fNk9qf) | 2x 10GbE RJ45,<br/>8x GbE |                       | | [*](https://github.com/bb-qq/r8152/issues/165) [%](https://github.com/bb-qq/aqc111/issues/37) |
| [Netgear XS508M](https://amzn.to/3GUwq8t)  | 1x 10GbE SFP+/RJ45,<br/>7x 10GbE RJ45 |           | | [*](https://github.com/bb-qq/r8152/issues/57) |
| [Ubiquiti UDM Pro](https://amzn.to/3rGdAvs) | 9x GbE         | 2x 10GbE SFP+              | ROUTER | [%](https://github.com/bb-qq/aqc111/issues/37) |
| [Ubiquiti USW-Aggregation](https://amzn.to/3IrUyQ7) | | 8x 10GbE SFP+ | | [%](https://github.com/bb-qq/aqc111/issues/41) |
| [Ubiquiti US-XG-6PoE](https://amzn.to/3rAZFqc) | 4x 10GbE RJ45(PoE)   | 2x 10GbE SFP+  | | [%](https://github.com/bb-qq/aqc111/issues/23) |
| [Ubiquiti USW-Pro-24-PoE](https://amzn.to/3GW3JrN) | 24x GbE RJ45(8x PoE) | 2x 10GbE SFP+ | | [*](https://github.com/bb-qq/r8152/issues/132) |
| Ubiquiti USW-Flex-XG | 1x GbE RJ45 PoE<br/>4x 10GbE RJ45 | | |  |

| []() | | | | |