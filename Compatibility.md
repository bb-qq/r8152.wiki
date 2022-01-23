This page summarizes the reports from users to investigate whether your hardware supports this driver or not. And you can find which ethernet dongle is popular.

You may also be interested in [Popular Switches](https://github.com/bb-qq/r8152/wiki/Popular-Switches) page to upgrade your network.

# Contributions

* Reports are accepted in [this thread](https://github.com/bb-qq/r8152/issues/135). 
* Of course, creating an individual issue to explain details is welcome. 
* Don't mind if there is already a report for the same environment. 
  * For other users, multiple reports are useful to determine stability and popularity.

***I would appreciate it if you join here!***

If you visited here from some external forums, please share URLs of them. I will gather reports from there and add them to this page.

# Meaning of Status

* **Not work**
  * Failed to install the driver or the device is not recognized correctly
* **Work**
  * The device seems to work correctly
  * It is expected to work stably, but further verification is needed.
* **Stable**
  * No major issue over 2 weeks
  * No major issue with large file transfer(at least 30min, speed degradation due to thermal throttling may occur)
* **Unstable**
  * Disconnection or other major issues are observed under long-term use or high load condition
* **Slow**
  * The device works, but it has performance issues

# Compatibility table

* Older models or models that come with less memory seem to have stability/performance issues of the USB Host controller or kernel driver.
  * However, since hardware seems to have individual differences, it is difficult to say whether drivers will work on your hardware or not.
* If you find the same configuration as yours in this table and want further information, click the "Status" and ask the author of its report.

| DS model               | product                                         | Status report             | Note |
|:-----------------------|:------------------------------------------------|:--------------------------|:------------------------|
| DS918+ (apollolake)    | [Plannex USB-LAN2500R](https://amzn.to/2ZISyAb) | Stable                    | Author's environment |
| DS918+ (apollolake)    | [CableCreation 2.5G Ethernet to USB Adapter](https://amzn.to/39yfZyj) | [Stable](https://github.com/bb-qq/r8152/issues/135#issuecomment-912132444) |  |
| DS918+ (apollolake)    | [CLUB 3D CAC-1420](https://amzn.to/2ZPmzKD)    | [Work](https://github.com/bb-qq/r8152/issues/32#issue-650843465) | 2 adapters  |
| DS918+ (apollolake)    | [CLUB 3D CAC-1420](https://amzn.to/2ZPmzKD)    | [Work](https://github.com/bb-qq/r8152/issues/39) |  |
| DS918+ (apollolake)    | [Cable Matters USB to 2.5G Ethernet Adapter](https://amzn.to/3FPKFtF) | [Work](https://github.com/bb-qq/r8152/issues/119) | |
| DS918+ (apollolake)    | [LLANO Wired 2500Mbps USB C 2.5G External Network Card](https://www.aliexpress.com/item/1005002532990873.html) | [Work](https://github.com/bb-qq/r8152/issues/155) | |
| DS918+ (apollolake)    | [UGREEN USB C to 2.5G Ethernet Adapter](https://amzn.to/3fzXmfE) | [Work](https://github.com/bb-qq/r8152/issues/164) | Need to use the front port. |
| DS1019+ (apollolake)   | [CLUB 3D CAC-1420](https://amzn.to/2ZPmzKD)     | [Stable](https://github.com/bb-qq/r8152/issues/135#issuecomment-890492582) | |
| DS1019+ (apollolake)   | [CLUB 3D CAC-1420](https://amzn.to/2ZPmzKD)     | [Work](https://github.com/bb-qq/r8152/issues/41) | |
| DS718+ (apollolake)    | [CLUB 3D CAC-1420](https://amzn.to/2ZPmzKD)    | [Work](https://github.com/bb-qq/r8152/issues/33) | |
| DS718+ (apollolake)     | [UGREEN USB C to 2.5G Ethernet Adapter](https://amzn.to/3fzXmfE) | [Stable](https://github.com/bb-qq/r8152/issues/135#issuecomment-895321625) | |
| DS718+ (apollolake)     | ? | [Work](https://github.com/bb-qq/r8152/issues/162) | |
| DS620slim (apollolake)  | [EDUP 2.5Gbps USB to Ethernet Adapter](https://amzn.to/3Al8ZCR) | [Work](https://github.com/bb-qq/r8152/issues/105) | |
| DS418play (apollolake) | [TP-Link TL-UE300 (1Gbps)](https://amzn.to/3KsgH2F) | [Work](https://github.com/bb-qq/r8152/issues/135#issuecomment-1006214778) | |
| DS418play (apollolake) | [CLUB 3D CAC-1420](https://amzn.to/2ZPmzKD)     | [Work](https://github.com/bb-qq/r8152/issues/44#issue-684185640) | |
| DS218+ (apollolake)    | [TP-LINK TL-UG310](https://www.tp-link.com.cn/product_992.html) | [Work](https://github.com/bb-qq/r8152/issues/23#issue-619608770) | |
| DS218+ (apollolake)    | CE-LINK RTL8153 Gigabit Ethernet Adapter | [Work](https://github.com/bb-qq/r8152/issues/40) | |
| DS218+ (apollolake)    | [DriverGenius CUG025](https://amzn.to/3nO0xqK) | [Work](https://github.com/bb-qq/r8152/issues/115) | |
| DS218+ (apollolake)    | [CLUB 3D CAC-1420](https://amzn.to/2ZPmzKD)      | [Work](https://github.com/bb-qq/r8152/issues/149) | |
| DS218+ (apollolake)    | [TRENDnet TUC-ET2G](https://amzn.to/2ZPmzKD)     | [Work](https://github.com/bb-qq/r8152/issues/149) | only running with USB 480MBit/s |
| DS1821+ (v1000)        | [UGREEN USB C to 2.5G Ethernet Adapter](https://amzn.to/3fzXmfE) | [Work](https://github.com/bb-qq/r8152/issues/164) | Need to use the front port. |
| DS1520+ (geminilake)   | [CableCreation 2.5G Ethernet to USB Adapter](https://amzn.to/39yfZyj) | [Stable](https://github.com/bb-qq/r8152/issues/57) | |
| DS1520+ (geminilake)   | [CLUB 3D CAC-1420](https://amzn.to/2ZPmzKD)     | [Work](https://github.com/bb-qq/r8152/issues/149) | Enabling Jumbo Frames (MTU 9000 bytes) MAY cause the driver to hang after heavy network usage/transfers. |
| DS920+ (geminilake)    | [CSL USB 3.0 RJ45 Fast Ethernet (1Gbps) Adapter](https://www.otto.de/p/607796922) | [Work](https://github.com/bb-qq/r8152/issues/135#issuecomment-918562720) | |
| DS920+ (geminilake)    | [CLUB 3D CAC-1420](https://amzn.to/2ZPmzKD)     | [Work](https://github.com/bb-qq/r8152/issues/85) | |
| DS920+ (geminilake)    | [CLUB 3D CAC-1420](https://amzn.to/2ZPmzKD)     | [Work](https://github.com/bb-qq/r8152/issues/149) | |
| DS920+ (geminilake)    | [TRENDnet TUC-ET2G](https://amzn.to/2ZPmzKD)    | [Work](https://github.com/bb-qq/r8152/issues/149) | only running with USB 480MBit/s |
| DS920+ (geminilake)    | [Plugable USBC-E2500](https://amzn.to/3rIVuZw)  | [Work](https://github.com/bb-qq/r8152/issues/73) | |
| DS920+ (geminilake)    | [CLUB 3D CAC-1420](https://amzn.to/2ZPmzKD)     | [Unstable](https://github.com/bb-qq/r8152/issues/160) |  |
| DS720+ (geminilake)    | [Alxum 2.5 Gigabit Ethernet Adapter](https://amzn.to/33XPdRA) | [Work](https://github.com/bb-qq/r8152/issues/135#issuecomment-1007333095) | |
| DS720+ (geminilake)    | ? | [Work](https://github.com/bb-qq/r8152/pull/83) | |
| DS420+ (geminilake)    | [Plugable USBC-E2500](https://amzn.to/3rIVuZw)  | [Unstable](https://github.com/bb-qq/r8152/issues/84) | |
| DS220+ (geminilake)    | [Ankmax UC312G2](https://amzn.to/3AlKvcD)       | [Unstable](https://github.com/bb-qq/r8152/issues/135#issuecomment-909378305) | |
| RS820+ (denverton)     | [CLUB 3D CAC-1420](https://amzn.to/2ZPmzKD)     | [Work](https://github.com/bb-qq/r8152/issues/90) | right port (rear) |
| DVA3219 (denverton)    | Noname USB 3.0 Ethernet Adapter | [Work](https://github.com/bb-qq/r8152/issues/161) | |
| DS1618+ (denverton)    | [UGREEN USB C to 2.5G Ethernet Adapter](https://amzn.to/3fzXmfE) | [Work](https://github.com/bb-qq/r8152/issues/150) | |
| DS1618+ (denverton)    | [UGREEN USB C to 2.5G Ethernet Adapter](https://amzn.to/3fzXmfE) | [Stable](https://github.com/bb-qq/r8152/issues/135#issuecomment-974916552) | |
| DS3617xs (broadwell)   | [CableCreation 2.5G Ethernet to USB Adapter](https://amzn.to/39yfZyj) | [Work](https://github.com/bb-qq/r8152/issues/60) | |
| DS916+ (braswell)      | [CLUB 3D CAC-1420](https://amzn.to/2ZPmzKD)     | [Stable](https://github.com/bb-qq/r8152/issues/114#issuecomment-828359849) | Only stable when use r8152-braswell-2.12.0-3.spk |
| DS916+ (braswell)      | [CLUB 3D CAC-1420](https://amzn.to/2ZPmzKD)     | [Unstable](https://github.com/bb-qq/r8152/issues/47) | |
| DS916+ (braswell)      | [CLUB 3D CAC-1420](https://amzn.to/2ZPmzKD)     | [Work](https://github.com/bb-qq/r8152/issues/180) | Auto-negotiation issue with [TP-Link TL-SG108-M2](https://amzn.to/3AqLhVu) switch. |
| DS716+ II (braswell)   | [CLUB 3D CAC-1420](https://amzn.to/2ZPmzKD)     | [Work](https://github.com/bb-qq/r8152/issues/82) | |
| DS716+ (braswell)      | [CLUB 3D CAC-1420](https://amzn.to/2ZPmzKD)     | [Work](https://github.com/bb-qq/r8152/issues/45) | |
| DS416play (braswell)   | [i-tec USB-C Metal 2.5Gbps Ethernet Adapter](https://i-tec.pro/en/produkt/c31metal25lan-2/) | [Stable](https://github.com/bb-qq/r8152/issues/135#issuecomment-893837661) | USB adapter needs to be plugged in the front port, both back ports are dropping connection all the time. |
| DS416play (braswell)   | [CLUB 3D CAC-1420](https://amzn.to/2ZPmzKD)     | [Work](https://github.com/bb-qq/r8152/issues/20) | The 2nd adapter is not working |
| DS416Play (braswell)   | [Sabrent NT-S25G](https://amzn.to/3KxKSVY)      | [Work](https://github.com/bb-qq/r8152/issues/102) | |
| DS216+ (braswell)      | [CLUB 3D CAC-1420](https://amzn.to/2ZPmzKD)     | [Unstable](https://github.com/bb-qq/r8152/issues/112) | |
| DS2415+ (avaton)       | [CLUB 3D CAC-1420](https://amzn.to/2ZPmzKD)     | [Unstable](https://github.com/bb-qq/r8152/issues/46) | |
| DS1815+ (avaton)       | [CLUB 3D CAC-1420](https://amzn.to/2ZPmzKD)     | [Unstable](https://github.com/bb-qq/r8152/issues/43) | |
| DS1515+ (avaton)       | [UGREEN USB C to 2.5G Ethernet Adapter](https://amzn.to/3fzXmfE) | [Unstable](https://github.com/bb-qq/r8152/issues/71) | |
| DS415+ (avaton)        | [CableCreation 2.5G Ethernet to USB Adapter](https://amzn.to/39yfZyj) | [Work](https://github.com/bb-qq/r8152/issues/62) | |
| DS415+ (avoton)        | [CLUB 3D CAC-1420](https://amzn.to/2ZPmzKD)     | [Tbd](https://github.com/bb-qq/r8152/issues/135#issuecomment-885032976) | |
| DS415+ (avoton)        | [CLUB 3D CAC-1420](https://amzn.to/2ZPmzKD)     | [Work](https://github.com/bb-qq/r8152/issues/38) | Using rear USB port (front 3.0 is not present on this model). |
| DS3615xs (bromolow)    | [Syncwire USB to Ethernet Adapter(1Gbps)](https://amzn.to/3KypZdp) | [Work](https://github.com/bb-qq/r8152/issues/35#issue-651137096) | Custom build for DSM 5.2 |
| DS220j (rtd1296)       | ? | [Unstable](https://github.com/bb-qq/r8152/issues/183) | |
| DS418 (rtd1296)        | [CLUB 3D CAC-1420](https://amzn.to/2ZPmzKD)     |  [Slow](https://github.com/bb-qq/r8152/issues/48) | |
| DS418j (rtd1296)       | [UGREEN USB C to 2.5G Ethernet Adapter](https://amzn.to/3fzXmfE) | [Untable](https://github.com/bb-qq/r8152/issues/59) | |
| DS416 (alpine4k)       | ? | [Work](https://github.com/bb-qq/r8152/issues/126#issuecomment-887207217) | |
| DS416 (alpine4k)       | [Cable Matters USB to 2.5G Ethernet Adapter](https://amzn.to/3FPKFtF) | [Work](https://github.com/bb-qq/r8152/issues/189) | Need to use front ports |
| DS416slim (armada38x)  | ? | [Not Work](https://github.com/bb-qq/r8152/issues/175) | "Cannot allocate memory" error occured since this model has only 512MB RAM |
| DS216j (armada38x)     | [UGREEN USB C to 2.5G Ethernet Adapter](https://amzn.to/3fzXmfE) | [Work](https://github.com/bb-qq/r8152/issues/72) | Port: USB3.0 at back |
| DS715 (alpine)         | ? | [Work](https://github.com/bb-qq/r8152/issues/162) | |
| DS414 (armadaxp)       | [CLUB 3D CAC-1420](https://amzn.to/2ZPmzKD)          | [Work](https://github.com/bb-qq/r8152/issues/30#issuecomment-858853338) | |
| DS214+ (armadaxp)      | ? | [Slow](https://github.com/bb-qq/r8152/issues/162) | |
| DS214play (evansport)  | [UGREEN USB C to 2.5G Ethernet Adapter](https://amzn.to/3fzXmfE) | [Slow](https://github.com/bb-qq/r8152/issues/56) | |
| DS1812+ (cedarview)    | [Sabrent NT-S25G](https://amzn.to/3KxKSVY) and more  | [Slow](https://github.com/bb-qq/r8152/issues/53) | 5 adapters are tested, but all of them are not working properly |
| DS1812+ (cedarview)    | [Sabrent NT-S25G](https://amzn.to/3KxKSVY)           | [Slow](https://github.com/bb-qq/r8152/issues/165) | |
| DS1512+ (cedarview)    | [CLUB 3D CAC-1420](https://amzn.to/2ZPmzKD)          | [Slow](https://github.com/bb-qq/r8152/issues/107) | |
| DS412+ (cedarview)     | [ASUSTOR AS-U2.5G](https://amzn.to/2ZRx1pi)          | [Slow](https://github.com/bb-qq/r8152/issues/7#issuecomment-894136471) | Worked only in the top rear USB3.0 port |
| DS412+ (cedarview)     | [CLUB 3D CAC-1420](https://amzn.to/2ZPmzKD)          | [Work](https://github.com/bb-qq/r8152/issues/86) | |
| DS412+ (cedarview)     | [Plugable USBC-E2500](https://amzn.to/3rIVuZw)       | [Work](https://github.com/bb-qq/r8152/issues/153) | |

| DS | []() | [Work]() | |